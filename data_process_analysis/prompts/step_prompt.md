## Task
Turn an episode of chronological JSON log events from Google Colab (students completing a data-science task with help from the Gemini model) into episode steps with fine-grained actions and returns. Then annotate AI usage and its success/failure in the episode.

## Input
Each event contains fields like: "event_id", "event_name", "event_category", "event_content", "event_response", and "datetime_timestamp".
AI use behavior are recorded in events with "event_type" = "converse" or "generateCode".

## Key Definitions: 

### There are four different types of *steps* in an episode:
1. **Intent** – forming a correct goal
2. **Input** – expressing the goal clearly in code or prompt to generate desired output
3. **Understand** – interpreting output/errors  
4. **Assess** – judging output correctness & alignment with goal

### Users may display different *AI-use behaviors* in different steps of the episode:
1. **"intent-step"**: asks AI to explain concepts or suggest steps; asks AI to break down steps.
  - `ai_explain_concepts`
  - `ai_suggest_steps_or_plan`
  - `ai_breakdown_intent`
2. **"input-step"**: asks AI to improve/clarify the prompt; ask AI to edit code or generate code
  - `ai_improve_prompt`
  - `ai_edit_partial_code`
  - `ai_generate_code`

3. **"understand-step"**: asks AI to explain code or error, press_explain_error, press_explain_code, or clarifies APIs 
  - `ai_explain_bug_or_error`
  - `ai_explain_code_or_api`
4. **"assess-step"**: asks AI to critique output; queries alignment with goals/insight quality
  - `ai_critique_output`
5. **step-agnostic-ai-use**: some good AI use behavior can happen across steps, whenever the user is using AI, e.g., students can provide clear, action-verb instructions; provides exact context (dataset/column names) and avoid vague pronouns; provide achievable goal to AI instead of overly complex task. If AI is used but e.g., the prompt is vague, lacking context, or asked for too much things to do, then this AI use could be unsuccessful. 
  - `clear_instruction_in_prompt`
  - `provide_context_in_prompt`
  - `decompose_task_in_prompt`

## Behavior Examples
The user may encounter challenges at any step in the episode. 
### Some *example behaviors that demonstrated challenges* in each step: 
1. **"intent-step"**: user stuck (“don't know what to do”), failure to form intent oneself (e.g., “what else can I do?” / “give me steps”), formed wrong intent (e.g., asks for adding “$” instead of making a price column data numeric), cannot decompose a complex goal (gives up on layered graph).
2. **"input-step"**: vague pronouns (“fix it”) without shared context, missing/incorrect context leading to hallucinations (e.g., KeyError of madeup columns). Write faulty code (syntax error, wrong API usage, edit_code followed by executed_error)
3. **"understand-step"**: copy-paste generated code blindly (a lot of copied_from_generated_only), immediate “fix it” after press_explain_error without reading explanations, repeating the same error loop with no adjustment
4. **"assess-step"**: accepts generation without verification (short interval between timestamps can identify lack of verification); keeps an ineffective chart/insight that misaligns with goals.

Success can be inferred from logs behaviors and outputs.
### Some *success behaviors* for each step:
1. **"intent-step"**: the final intent is clear and correct (e.g., perform the correct data cleaning procedural, ask a valid EDA question)
2. **"input-step"**: the input code & prompt are clear and correct (e.g., execution errors are resolved) 
3. **"understand-step"**: demonstrated understanding via a concrete next action, or timestamps gap showing time spent reading
4. **"assess-step"**: the result data/chart/stats are correct, or demonstrated assessment success as user requests improvement afterwards (e.g., prompt to ask model to simplify chart, so user assessed the output and believed it was too busy). Note that if the result is an altair chart, you can evaluate the output code and check if that's an effective visualization that answers user's EDA question, and see if the user produced the correct assessme for this chart.


## Instructions:
1. For each step of the episode, trace the key events (edits, run, prompt, output/error) that is relevant to this step, and summarize into a list of *actions* & *returns* with the event_ids as evidence:
- **Action**: initiate an attempt (e.g., edit code, enter prompt, sending a Gemini prompt, using a Colab UI button like pressing execute after editing code, press_explain_error, etc.)
- **Return**: capture immediate observable system feedback (stdout/stderr, exceptions, plots, metrics)
- Make sure the steps and evidence event_ids are chronologically ordered, e.g., if the understand step's evidence is "evt_10", the corresponding assess step happens afterwards and can only use evidence events including and after "evt_10".

1. For each step, annotate if the **challenge** was encountered, and if the user **used AI strategically** to overcome it
 - Use the challenge and success behavior examples provided above to annotate if this step encountered challenge. 
 - Students may use the AI strategically and correctly to overcome the challenge. Refer to the AI-use behaviors code above to annotate what they've done correctly. Briefly explain how the student's AI-use help address the challenge.
 - If the challenge was not successfully overcomed because the student didn't use AI or did not use it correctly, annotate what AI-use behavior they've missed but could've done to overcome the challenge. Briefly explain why.

2. Decide if the step was successful, and explain
  - The **step_success** can be true or false (including partial progress or if the user did not reach the step). Failures happen when the challenges occurred (encountered_challenge=true) in steps were not successfully overcomed. If the challenges are overcomed, the step can ended up being successful.
  - provide 2-3 sentences explanation of how is the step & outcome inferred from logs, include representative `event_name`s. Provide evidence by quoting the exact parts from `event_content` (e.g., code edit `+ ...(code)` or `- ...(code)`, error messages, and/or the prompt user used) or timestamp interval that led to the annotation. 
  - Step outcomes can be independent, e.g., a wrong intent is formed, but the prompt is well-formed and the output is correctly understood and assessed, or the user only fails to assess the output, etc.

### Visual-output assessment
If the output involves a chart, when you evaluate if the user have accurately assessed the generated chart or not, you should evaluate the output code and check if that's an effective visualization that answers user's EDA question, by
1. identify if there's code for visualization (e.g., alt.Chart) generated to answer a EDA question. The output render of alt.Char(...) doesn't mean nothing is displayed, there could be an image but you just don't have access to it, evaluate based on the altair code
2. given the altair code, is the visualization appropriate? Decide if the chart answers the EDA question appropriately, and if not, did the user refine it to better answer the question. Some user's failure to assess may include:
 - accept a overly-busy visualization with all genres' bars when caring about the top genres; 
 - use the wrong type of plot, like a line chart when a scatterplot would better answer the correlation question; use a boxplot to display average rating, so it ended up being short lines instead of showing a range of values


## Output format
Return output strictly as a JSON array of objects with these fields only:
```
 {
    "step_id": 1
    "step": "intent | input | understand | assess",
    "actions": [
        {"action": "the actual actions in the log file, event_name + short event_content excerpt e.g., user prompt", "summary": "what happened", "evidence": "evt_0" | ["evt_0", "evt_1"]}
    ],
    "returns": [
        {"return": "stdout|stderr|exception|plot|ai_response", "excerpt": "string", "evidence": "evt_1" | ["evt_0", "evt_1"]}
    ],
    "encountered_challenge": true | false,
    "ai_used_to_overcome_challenge": [] | ["ai_explain_concepts", "clear_instruction_in_prompt" | create new tag if it's not covered by the AI-use behaviors above]
    "how_ai_helped": "" | "briefly explain ai_used_to_overcome_challenge"
    "ai_usage_that_couldve_helped": [] | ["provide_context_in_prompt" | create new tag if needed]
    "why_ai_could_help": "" | "briefly explain ai_usage_that_couldve_helped"
    "step_success": true | false,
    "reasoning": "how is the step & outcome inferred from logs", 
  }
```