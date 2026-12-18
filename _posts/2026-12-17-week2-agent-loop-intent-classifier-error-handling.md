---
title: "Loop, intent classification, budget check and error handling of CI troubleshooting"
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
Imagine the task at hand is to analyze a build failure in a continuous integration (CI) sytem. The analysis will provide the root cause, fix and next step to solve that failure. 

## Intent Classification
Your agent should not write a python program if it is intended to recieve and process order from a food menu. This is where understanding the intent of the user query is very important before planning for that query.

In our CI agent, we categorized three intents
1. CI_RELATED: user wants to investigate and troubleshoot a build failure. Only this type of intent will be served.

2. CI_UNRELATED: Unrelated to build failure investigation for example write a python program to invert a binary tree

3. CI_AMBIGUOUS: User request is insufficient, unclear and lack of context.

We provide our LLM with necessary schema so that it can select the best intent for user prompt. This information are as follow
1. System prompt or `instructions`
2. `input` with available intents and their reasons
3. `text` with schema

Our agent will server user prompt only if the prompt is CI_RELATED. 
## Three APIs for this mock CI system 

    1. get_build_status(build_id): 
    it takes a build_id and returns a json output that represents several properties of that build e.g., commit_id, workflow, status etc.
        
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

    2. get_failure_logs(build_id): 
    Given a build id, this API returns a json payload describing the code that produces this failure. In this mock CI, it fails in integration test.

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

    3. inspect_commit(commit_id): Given a commit_id, this API returns the owner, email address, diff summary of  so that it is useful to understand what changes were made in that commit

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



## Do we need an agentic loop for this task?
I asked this question first before implementing the loop. If we can solve this problem in sequential fashion, we don't need to implement a loop. Lets see if this problem can be solved sequentially. We are given a failed build id 1042 to find the root cause, fix and next action.

### Sequential program
``` 
def getAnalysisReport(build_id):
    response = ""
    build_log = get_build_status(1042)  #Our program decides to call get_build_status
    if build_log[1042]['status'] == "failed":
    failure_log = get_failure_logs(1042) #Our program decides to call get_failure_logs(build_id)
    commit_id = failure_log
    commit_log = inspect_commit(commit_id) #Our prgram decides to call inspect_commit(commit_id)
    
    response = analyze(
        build_log,
        failure_log,
        commit_log
    )
    return response

```
It turns out that our `getAnalysisReport(build_id)` can be sufficient to solve our problem at hand. really?
Here is the distinction of thinking - ** The limitation is not solving the problem but anticipate every possible scenario **. What our `getAnalysisReport` respond for the following situation

    1. Failure logs are unavialbe # Need another predefined rule
    2. Commit ID is missing # Need another predefined rule
    3. Failure is caused by insfrastructure # Need another predefined rule

Our program can still handle these rules. However, the more scenario happens, the more our program accumulates these predefined rule and workflows. Our program essentially trying to anticipate every possible troubleshooting path before building the response. 

An agent becomes helpful in such scenario by making a decision instead of enumerating many/all possible predefined rule paths. The benefit of using agent is dynamic selection of rules/tools/apis over branching each possible scenario or combination of them and testing each such branch. Lets see some benefits of dynamic selection.

    1. If build passed, agent will provide final response
    2. If build failed because of a test failure, it might retrieve failure logs and inspect the commit
    3. If failure logs indicate an infrastructure issue, it might investigate different tool
    4. If the aviable information is in sufficient, it might request additional information
         
                 
### Why agentic loop?
At this point, we are convinced that agentic selection wins over enumerating predefined rules that are found in conventional programming. But do we really need a loop for that?
Lest deep dive the proble at our hand.

**First LLM Call:**

    USER: Why did build 1042 fail?  
    LLM: I need the build status. SELECT get_build_status(1042)
    PROGRAM: Executes the call and gets the resul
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

This is a repeated interaction which can be viewed as follows. However, the loop is essential for the repeated selection of the tools but it is not essential for the agent.

![agentloop](/assets/images/llm_loop.png)
## Agent Loop
An agent loop is LLM with tool calls using environmental feedback until the work is finished. This is iterative but not in a single line. That is why it is called loop. A typical agent loop structure is 
```
    llm_response = LLMCall()

    while budgetExists :
        - identify intent of the promot
        if intent is Known:
            Select the tool (if any) based on previous response
            If there is no tool call:
                return FinalResponse

            # tool iterations
            for each tool:
                Execute tool # Note your application executes the tool, not LLM. LLM just selects the tool based on prompt
                Store tool execution result
            
            #Budget Check
            If budgetExhausted:
                return FinalResponse with budget limitation

            llm_response = LLMCall() # This call with tool execution result
```


### Loop in our CI agent
At a first glance, it looks like an infinite loop. However, it is not. The tool round check at the end of loop determines if we need an exit from this loop. The condition  `if iteration >= MAX_TOOL_ROUNDS:` check if we need to return from this loop.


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
We can't run LLM indefinitely because this will exhaust our budget. So, we need constraints to limit the iteration of the loop. This limit can be llm tool call round, total number of LLM call, total monetary budget for each request and so on. In our mock CI agent, this number of tool call round.

We assumed that LLM will be able to select a sequence of tool(s) that will eventually lead to our final answer. In each LLM call, we get a list of tools selected by LLM. This could be a single element or multi element lists. Our CI agent permits such 3 rounds of tool calls iteration. This is one round of tool calls. We will get three rounds of tool calls for this agent which is our exit condion i.e., budget check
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

However, our assumption might be wrong. In that case, we will send an inconclusive response to the user

## Error Handling
Tool call can fail permanetly or termporarily. If an api returns 5** error, the failure could be temporarily. On the other hand, if the api contract is broken then the call will fail permanently. A tool call can fail or crash for unknown reason. 

No matter the cause of the failure, our program should gracefully handle the call failure and send the failure log to the LLM. It will help LLM to decide if that call needs to be selected again or not.

In our CI agent, we wrap the tool call with `try ... except` block and feed the `response` back to LLM. In a production grade agent, Error handling shoul be robust and retry mechansim should be in place for services.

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