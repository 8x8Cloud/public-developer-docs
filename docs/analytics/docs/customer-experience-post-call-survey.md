# Post Call Survey

> 📘 **Post-call survey reporting has moved under the umbrella of Contact Center reporting.**
>
> For general access and structure guidelines, please refer to the documentation on the [CC Historical Analytics Summary Reports](/analytics/docs/cc-historical-analytics-summary-report)  and the [CC Historical Analytics Detailed Reports](/analytics/docs/cc-historical-analytics-detailed-report).
>
> The [API specification](/analytics/reference/cc-historical-report-create) is also available.
>
>

## Creating reports

Post-call survey data is available via the CC API (v7 and later) in either summary or detailed form:

| Report name | Type | Description |
| --- | --- | --- |
| surveys-summary | Summary | Overall metrics for the time period, grouped together by time according to the `granularity` parameter, and by an additional `groupBy` parameter. |
| survey-questions-summary | Summary | Question-by-question aggregates for one or more surveys. |
| detailed-reports-survey | Detailed | Tabulated individual survey response data. |

Full details are available at the [`GET /report-types` endpoint](/analytics/reference/cc-historical-analytics-report-types).

Please see the corresponding documentation for the [CC Historical Analytics Summary Reports](/analytics/docs/cc-historical-analytics-summary-report)  and the [CC Historical Analytics Detailed Report](/analytics/docs/cc-historical-analytics-detailed-report) respectively for more specific documentation on how to create reports using these endpoints, and how to collect the data they specify.

> ❗️ **Post-call survey data is only available in CC API version 7 or later**
>
>

## Fields and terms

### Survey lifecycle metrics

Surveys go through many states as customers interact with them. We track those states, and report the data in the survey-summary report using this vocabulary:

| Field name | Definition |
| --- | --- |
| Offered | The survey/question was presented to the user |
| OptedIn | The user chose to take the survey |
| Started | Some amount of the survey/question audio was presented to the user |
| Completed | The user has completed the question interaction, or in the context of a survey, completed all questions and any final script segments |

> 📘 **Agent-assisted surveys**
>
> For agent assisted surveys and standalone surveys (surveys with no IVR component), there is no IVR interaction to detect these states from. Any such survey that is started is therefore counted as `Offered` and `OptedIn` at the point it starts, whether or not the IVR Post Call Survey node was used.
>

> 📘 **Multiple surveys in one interaction**
>
> If more than one survey is offered during an interaction, only the last survey generates metrics.
>

### Question metrics

In the question-summary report, we collect data on how users specifically interact with individual questions.

| **Field name** | **Definition** |
| --- | --- |
| Answered | The user submitted a response to the question |
| Skipped | The user did not submit a response to the question before a timeout |
| HungUp | The user ended the call during the question audio or response period |

This report also has a notion of `valid` and `invalid` inputs, and aggregates the keypad user input received in the survey in these separate categories.

### Score metrics

| Field Name | Definition |
| --- | --- |
| achievableScore | The maximum score for a question. Or, in the case of a summary context, the sum of all maximum scores in the aggregation. |
| actualScore | The score provided by the customer in response to the question. Or, in the case of a summary context, the sum of all provided scores in the aggregation |
| score | the ratio of `actualScore / achievableScore` |

This report also has a notion of `valid` and `invalid` inputs, and aggregates the keypad user input received in the survey in these separate categories.

### Detail metrics

Detailed data for surveys and questions is available via our detailed reports API, in the `detailed-reports-survey` report. Each survey response is returned as a list of items, each with a `key`, a `label` and a `value`. The keys of a survey response are:

| **Key** | **Description** |
| --- | --- |
| `achievableScore` | The maximum score for all validly answered numerical questions on the survey |
| `actualScore` | The score provided by the customer in response to all numerical questions on the survey |
| `agentGroupIds` | The list of all agent group ids that any agents involved with the survey are in |
| `agentGroupNames` | The name of all agent groups from the `agentGroupIds` field |
| `agentIds` | Ids of agents that participated in the associated call |
| `agentNames` | Names of agents from the `agentIds` field |
| `answeredQuestions` | Number of questions answered: scale and yes/no questions with a valid answer, plus voice comment questions with a recording. `0` when no question was answered; null for surveys recorded before CCA 2.14 |
| `callerName` | Caller ID name for non-agent member of the associated call |
| `callerNumber` | Caller ID number for non-agent member of the associated call |
| `channelId` | The channel associated with the call the survey was on |
| `endTime` | Timestamp for the end of the survey |
| `interactionIds` | Interactions associated with this survey |
| `queueIds` | Queue ids that the associated call interacted with |
| `queueNames` | Names of the queues from the `queueIds` field |
| `results` | The answers to the survey's questions, as a list of objects with the keys in the next table |
| `startTime` | Timestamp for the start of the survey |
| `surveyDuration` | Duration of the survey, in milliseconds |
| `surveyId` | ID of the survey |
| `surveyIsDeleted` | Whether the survey is currently deleted, as the text "true" or "false" |
| `surveyName` | Name of the survey |
| `surveyNormalizedScore` | The mean of the survey's `results[].normalizedScore` values, on a 0–100 scale with no decimals; null when no question has a normalized score, which includes every survey recorded before CCA 2.14 |
| `surveyScorePercentage` | `actualScore / achievableScore` as a percentage, with no decimals; null when `achievableScore` is 0 |
| `surveyType` | One of "StayOnCall", "Callback" |
| `transactionIds` | List of transaction ids associated with the survey. For more information about transaction IDs, [please review the documentation.](https://support.8x8.com/contact-center/8x8-contact-center/agents/how-to-get-transaction-ids-in-8x8-contact-center) |
| `voiceMessagesCollected` | Number of voice comment questions with a recording. `0` when there is none; null for surveys recorded before CCA 2.14 |

Each object in `results` has these keys:

| **Key** | **Description** |
| --- | --- |
| `answerDigit` | In the case of a keypad input question with a response, the digit pressed; otherwise, null |
| `answerType` | One of "Recorded", "Skipped", "Valid", "Invalid" |
| `normalizedScore` | Score of a scale or yes/no question with a valid answer, on a 0–100 scale with no decimals: the digit's position between `scaleMin` and `scaleMax`, or 0 and 100 for no and yes; null for skipped, invalid and voice comment answers, for a scale whose `scaleMin` equals `scaleMax`, and for surveys recorded before CCA 2.14 |
| `questionId` | Identifier of the question, unique within its survey |
| `questionTitle` | Title of the question |
| `questionType` | One of "Scale", "YesNo", "VoiceComment" |
| `scaleMax` | Maximum valid score for the question |
| `scaleMin` | Minimum valid score for the question |
| `voiceRecordingUuid` | The uuid of the recording, if the question is a voice comment |

`surveyNormalizedScore` and `surveyScorePercentage` can differ for the same survey. `surveyNormalizedScore` gives every scored question the same weight. `surveyScorePercentage` adds up points, so a question with a wider scale weighs more.

For example, a survey has a scale question from 1 to 5, answered 1, and a yes/no question, answered yes:

| | Scale question (1 to 5), answered 1 | Yes/no question, answered yes | Survey |
| --- | --- | --- | --- |
| Normalized score | `normalizedScore` 0 | `normalizedScore` 100 | `surveyNormalizedScore` 50, the average of 0 and 100 |
| Points | 1 of 5 | 1 of 1 | `surveyScorePercentage` 33, from 2 of 6 points |

### Grouping and filtering

Survey-summary PCS reports are automatically grouped by survey, and question-summary reports are similarly grouped by survey and additionally by question. These grouped results can be filtered by providing survey ids, queue ids, or agent ids as specified by the documentation (link) in an additional `filters` array placed inside the `groupBy` object.
