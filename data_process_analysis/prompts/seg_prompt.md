## Task
Turn a chronological JSON log of events from Google Colab (students completing a data-science task with help from the Gemini model) into episode segmentation.

## Key Definitions:
**Episode**: A contiguous sequence of actions (form intent, form input, understand output, assess output) driven by a single **overall intent** (e.g., "remove duplicates in data column X", "fit a regression model to predict Y," "creating visualization to analyze the trend of Z"). An episode ends when the student succeeds, gives up, or pivots intent. 

**Decision boundary** for different intent (and thus split into new episode):
- a different EDA question is a different intent
  - a different plot is a different intent, even if it visualize the same relationship or answer the same EDA question
- cleaning a different column is a different intent
  - removing outliers is different intent from making a column dtype numeric, even if they are both cleaning the same column

**Episode Steps**: each episode includes the following four steps, or early stops/failures may not reach beyond step 1:
1. Form Intent: Deciding what needs to be done to progress the task (e.g., remove outliers in a column, create a bar chart, refine a visual by sorting by count, clarify concept, break down a complex goal). Each unique intent should start a new episode. Writing comments and prompting model are common behaviors that can be used to infer intent.
2. Form Input: Translating intent into input (Python code in edit_code or an AI prompt in converse or generateCode) that can generate the desired result.
3. Understand Output: Reading and interpreting the system's response (llm output in event_response, executed_output, error messages in executed_error, plots, tables, or text).
4. Assess Output: Evaluating whether the output is correct, useful, and aligned with the intended goal.


## Instructions:
1. Segment logs into episodes:
- Start a new episode when you observe a clear change in intent (refer to the decision boundary above, e.g., different column to clean, different model to build, or sustained error-fix loop followed by intent pivot), OR if there is a time gap ≥ 15 minutes *between consecutive events* (use "datetime_timestamp").
- Make sure all logs events are covered in the splitted episodes. Episodes should be consecutive, starting from the very first log to the very last one.
- Prefer fewer coherent episodes unless there is a clear goal shift or long gap.
- An episode must have start_time and end_time (datetime_timestamp) from the first/last event in that episode.

2. Identify the episode's overall intent:
- Infer from code, prompts, and outputs (e.g., remove outliers in a column, create a bar chart, refine a visual by sorting by count). Write 1-2 sentences describing what the user was trying to do and what happened inferred from the log events.


## Output Format (JSON array of episode objects):
```json
{
  "episode_id": 1,
  "timestamp_start": "datetime_timestamp",
  "timestamp_end": "datetime_timestamp",
  "events": ["evt_0", "evt_1", ... all event_ids in the episode]
  "overall_intent": "inferred user intent from logs",
}
```
