---
title: "Loop, intent classification, budget check and error handling of CI troubleshooting agent"
date: 2026-12-17
categories:
  - AI Engineering
tags:
  - AI Agents
  - LLM
  - Tool Calling
  - Software Engineering
---

## Problem Definition: 
Imagine the task at hand is to analyze a build failure in a continuous integration (CI) sytem. The analysis will provide the root cause, fix and next step. 

## Intent Classification
Your agent should not write a python program if it is intended to recieve the food order and process it. This is where understanding the intent of the user query is very important before planning for it.

In my CI agent, I categorized three intents
1. CI_RELATED: User wants to investigate and troubleshoot a build failure. Only this type of query will be served.

2. CI_UNRELATED: Unrelated to build failure investigation for example write a python program to invert a binary tree.

3. CI_AMBIGUOUS: User request is insufficient, unclear and lack of context.

I provide  LLM with necessary schema so that it can determine the exact intent of the user request. To do so, I provided system instructions, my intent dictionary and schema definition to LLM so that it can classify the query internt correctly.

1. System prompt or `instructions`
2. `input` with available intents.
3. `text` with schema

The agent will serve user prompt only if the prompt is CI_RELATED. 

## Three APIs 
I created three mock APIs so that the CI agent can use them as a tool. Though they are mocked API, they serve the purpose of the project. Incrementally, I will improve these APIs and hopefully build a datasets for the CI build system.

1. `get_build_status(build_id):` 
    It takes a build_id and returns a json output that represents several properties of that build e.g., commit_id, workflow, status etc.
        
        "1042": {
            "build_id": "1042",
            "repository": "payment-service",
            "branch": "main",
            "commit_id": "a83f92c",
            "workflow": "python-tests",
            "status": "failed",
            "failed_job": "integration-tests",
            "failed_step": "Run pytest"
        }

2. `get_failure_logs(build_id):` 
    Given a build id, this API returns a json payload describing the test code that find this failure. 

        "1042": """
            ============================= test session starts ==============================
            tests/integration/test_payment.py::test_payment_timeout FAILED

            =================================== FAILURES ===================================
            ___________________________ test_payment_timeout _________________________________

                def test_payment_timeout():
                    response = process_payment(timeout=5)
            >       assert response.status == "timeout"
            E       AssertionError: assert 'failed' == 'timeout'

            tests/integration/test_payment.py:42: AssertionError

            =========================== short test summary info ============================
            FAILED tests/integration/test_payment.py::test_payment_timeout
            1 failed, 18 passed
            """

3. `inspect_commit(commit_id)`: Given a commit_id, this API returns the owner, email address, diff summary of the production code so that it is useful to understand what changes were made in that commit
    
    ```
        "a83f92c": {
            "commit_id": "a83f92c",
            "author": "developer@example.com",
            "message": "Refactor payment timeout handling",
            "changed_files": [
                "payment/processor.py",
                "tests/integration/test_payment.py"
            ],
            "diff_summary": """
            payment/processor.py:

            Before:
                if elapsed > timeout:
                    return PaymentResponse(status="timeout")

            After:
                if elapsed >= timeout:
                    return PaymentResponse(status="failed")
            """
        }

## Do I really need a loop?
I asked this question first before implmenting anything. My inutition was - if I can solve this problem sequentially, I don't need a loop. Based on this intuition, I make a mental model of sequential approach to solve this problem. Here is my pseudo-algorithm for the conventional program to solve it.

### Sequential program
``` 
def getAnalysisReport(build_id):
    # The program SELECTs and EXECUTES get_build_status(build_id)
    build_log = get_build_status(1042)  

    response = ''
    if build_log[1042]['status'] == "failed":
        #The program SELECTs and EXECUTES get_failure_logs(build_id)
        failure_log = get_failure_logs(1042) 

        #The program SELECTs and EXECUTES inspect_commit(commit_id)
        commit_log = inspect_commit(commit_id) 
    
        response = analyze(
            build_log,
            failure_log,
            commit_log
        )
    return response
```
It turns out that the conventional program can be sufficient to solve our problem at hand with the following catches. 
    1. Determining which fuction call (s) should make first 
    2. Making those function call (s)
    3. Retrieving their logs
    4. Analyzing the logs 
    5. Decide if any other calls based on the analysis
    6. Otherwise, prepare the final response

Lets do some pressure test of the above conventional program. Say, the build is failed for an infrastructure issue in the build system or some other services are broken. In this case, our conventional program also needs to check those rules. The more dependencies, the more rule check - can you see the bottlenecks? A myriad if-else ladder of decision making rules. A new rule makes another layer in that ladder and eventually it becomes a fragile system. So, our conventional program eventually fails to handle the situations of every possible scenario.

LLM chimes in this scenario and gracefully handle such situations. Here is the distinction of thinking - **The limitation is not solving the problem but anticipate every possible scenario**. 

An agent becomes helpful in such scenario by making a decision instead of enumerating many/all possible predefined rule paths. The benefit of using agent is dynamic selection of rules over branching each possible scenario or combination of them. Lets see some benefits of dynamic selection by the agent.

    1. If build passed, agent will provide final response
    2. If build failed because of a test failure, it might retrieve failure logs and inspect the commit
    3. If failure logs indicate an infrastructure issue, it might investigate different tool
    4. If the aviable information is insufficient, it might request additional information
         
                 
### Why agentic loop?
At this point, we are convinced that agentic selection wins over conventional program's predefined rule. But do we really need a loop for that?
Lest dive deep on how LLM selects a tool, program executes that tool and then feed the tool result to LLM.

**First LLM Call:**

    USER: Why did build 1042 fail?  
    LLM: I need the build status. SELECT get_build_status(1042)
    PROGRAM: Executes the call and gets the result
    However, LLM have not seen the result yet. 
    So, we need to send the result back to LLM

**Second LLM Call**:

    LLM: The build failed. I need the failure logs. SELECT get_failure_logs(1042)
    PROGRAM: Executes the call and get the results. 
    However, LLM has not seen this result yet. 
    So, send the result to LLM back

**Third LLM call**

    LLM: Need to inspect commit for this failure. SELECT inspect_commit(commit_id)
    PROGRAM: Executes the call and get the results
    However, LLM has not seen this result yet. 
    So, send the result to LLM back
       
**Fourth LLM Call**

    LLM: I have enough information, Here is the final response
    PROGRAM: returns the final response to the USER
    USER: sees the final response

This is a repeated interaction which can be viewed in the following diagram. Please note that, the loop is essential for the repeated selection of the tools but it is not essential for the agent.

![agentloop](/assets/images/llm_loop.png)
## Agent Loop
An agent loop is LLM with tool calls using environmental feedback until the work is finished. This is iterative but not in a single line. That is why it is called loop. The agent loop for CI agent is as follows.
```
    llm_response = LLMCall()

    while budgetExists :
        - identify intent of the promot
        if intent is Known:
            Select the tool (if any) based on previous response
            If there is no tool call:
                return FinalResponse

            # tool iteration round
            for each tool:
                # Application executes the tool, not LLM. LLM just selects the tool
                Execute tool 
                Store tool execution result
            
            #Budget Check
            If budgetExhausted:
                return FinalResponse with budget limitation
            # This call with tool execution result
            llm_response = LLMCall() 
```

The tool round check `if iteration >= MAX_TOOL_ROUNDS:` to determine if the loop needs an exit. The code snippet for the CI Agent loop is as follows;

```
while True:
        
        tool_calls = [
            item
            for item in response.output
            if item.type == "function_call"
        ]
        print("****************************************")
        print("Tool round iteration count: ", iteration)
        print("Number of tools: ", len(tool_calls))
        if not tool_calls:
            return f"{response.output_text}"
        
        tool_outputs = []
        for tool_call in tool_calls:
            tool_name = tool_call.name
            print(f"Tool name: ", tool_name)
            
            # Handling error execution if one tool executions raises
            # any error, it should be gracefully handled and sent
            # the error result to LLM for the next tool selection decision
            # or generating final response
            try:
                arguments = json.loads(tool_call.arguments)
                tool_object = ci_tool_registry.get(tool_name)
                if tool_object is None:
                    result = f"No tool found {tool_name}"
                else:
                    result = tool_object.execute(arguments)
            except Exception as ex:
                error_msg = f"Tool execution failed {str(ex)}"
                result = error_msg
            
            tool_outputs.append({
                "type" : "function_call_output",
                "call_id": tool_call.call_id,
                "output" : str(result)
            })

        #No more budget allowed for tool iteration, so agent will
        # return the final responses' output
        iteration += 1
        if iteration >= MAX_TOOL_ROUNDS:
            print("Iteration budget finished")
            response = client.responses.create(
                model = MODEL,
                previous_response_id= response.id,
                instructions=instructions,
                input=tool_outputs,
                tools= available_tools,
                tool_choice="none" # No need any tool
            )
            return response.output_text

        response = client.responses.create(
                model=MODEL,
                previous_response_id= response.id,
                instructions=instructions,
                input=tool_outputs,
                tools= available_tools,
                tool_choice="auto" 
        )
```

## Budget Check:
We can't run LLM indefinitely because this will exhaust our budget. So, we need constraints to limit the iteration of the loop. This limit can be llm tool call round, total number of LLM call, total monetary budget for each request and so on. In this CI agent, I define the budget as tool call round.

The assumption is that LLM will be able to select a sequence of tool(s) that will eventually lead to the final answer. In each LLM call, program gets a list of tools selected by LLM. This could be a single or multiple tools. The CI agent permits such 3 rounds of tool calls iteration. The following code snippet is what I mean by a tool call round.
```
    tool_outputs = []
    for tool_call in tool_calls:
        tool_name = tool_call.name
        print(f"Tool name: ", tool_name)
        
        # Handling error execution if one tool executions raises
        # any error, it should be gracefully handled and sent
        # the error result to LLM for the next tool selection decision
        # or generating final response
        try:
            arguments = json.loads(tool_call.arguments)
            tool_object = ci_tool_registry.get(tool_name)
            if tool_object is None:
                result = f"No tool found {tool_name}"
            else:
                result = tool_object.execute(arguments)
```

However, the assumption - LLM will select tools that will help the aget to get the final response - could be wrong. The three iterations of tool selection could be finished before getting the final response. In that case, the agent will send an inconclusive response to the user.

## Error Handling
Tool call can fail permanetly or termporarily. If an api returns 5** error, the failure could be temporarily. On the other hand, if the api contract is broken then the call will fail permanently. A tool call can fail or crash for unknown reason. 

No matter the cause of the failure, the agent should gracefully handle the call failure and send the failure log to the LLM. It will help LLM to decide if that call needs to be selected again or not.

In this CI agent, I wrap the tool call with `try ... except` block and feed the `response` back to LLM. In a production grade agent, error handling and retry mechanism should be robust. I will eventually refactor the code to introduce retry mechanism.

## OUTPUT

### Succes response
```
MacBookPro:tool_agent agb$ python3 main.py
Why did build 1042 fail? 
****Selection of INTENT and its REASONING by the model****
Selected intent CI_RELATED
Reason for selection: The user wants to know why a specific build failed.
****************************************
Tool round iteration count:  0
Number of tools:  2
Tool name:  get_build_status
Tool name:  get_failure_logs
****************************************
Tool round iteration count:  1
Number of tools:  1
Tool name:  inspect_commit
****************************************
Tool round iteration count:  2
Number of tools:  0
Build **1042** failed in the `integration-tests` job: `test_payment_timeout` expected `"timeout"` but got `"failed"`. The other 18 tests passed.

Commit `a83f92c` changed the timeout branch to return `"failed"` instead of `"timeout"` and changed the threshold from `>` to `>=`.

**Recommended next action:** Restore `"timeout"` as the status returned by the timeout branch and rerun the integration tests.
```