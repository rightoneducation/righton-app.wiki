# Feature Description:

Short Answer Responses are a new feature that spans `play`, `host` and `networking` and allows for students to enter short answers into a text box instead of selecting from a set of multiple choice options. Below is an excerpt from the Figma files show the desired input condition on `play`:

<img width="561" alt="Screenshot 2023-10-30 at 1 22 55 PM" src="https://github.com/rightoneducation/righton-app/assets/79417944/1d782b0f-5815-4df8-905b-1a79a9f48daf">

# Requirements:
While the input itself is straightforward, the implications of this feature are many. To successfully integrate this feature, we have needed to process the incoming data from the student in two ways. Firstly, we need to normalize the data so that all student information has the same shape. Secondly, we need to find equality between both the correct answer and each student answer. This allows us to determine scores as well as group similar answers for features like Real Time Responses and Featured Mistakes. These two parts make up the flow of the data from the input to `host`. The following subsections will firstly outline this broad flow of data and then breakdown both normalization and equality checks in further detail. 

## Overall Data Flow:
The data flow for the Short Answer Responses is as follows:

`play`:
* Student enters answer in QuillJs pad:
QuillJS delta is written to localstorage onchange of pad, the quickest way of writing and fetching data to the pad in case the user refreshes

* Student submits answer:
Data is normalized using `handleNormalizeAnswers()` (more info on this in Normalize Answer section, below). This data is stored as a ITeamAnswerContent object, located in the ITeamAnswer object. TeamAnswerContent has the following shape:

```
export interface INormAnswer {
  value: string | number;
  type: AnswerType;
}

export interface ITeamAnswerContent {
  delta?: string;
  rawAnswer?: string; 
  normAnswer?: INormAnswer[];
  percent?: number;
  multiChoiceAnswerIndex?: number | null;
  isSubmitted?: boolean;
  currentState: GameSessionState | null;
  currentQuestionIndex: number | null;
}
```

The ITeamAnswerContent object stores the delta for easy writing to the quill object. It stores the rawAnswer to preserve the actual input of the student with mild cleanup (removal of linebreaks etc) for use on `host`. `normAnswer` stores an array of normalized subobject, each representing a section of the answer that may be the correct answer. This is the array that will be compared to the correct answer and to other answers.

* Host receives student answers:
As students submit answers, `host` parses each of these answers, comparing their `INormAnswer` arrays to the correct answer and previously submitted answers. It does this via `buildShortAnswerResponses()`. As this comparison is happening, `host` is then writing a `IResponse` object to the `Question` on the backend (none of the apps subscribes to this, so it doesn't trigger any other actions). This prevents a cascading of subscriptions and allows us to save all answer data to be easily retrieved via the question (either for analytics or later on in host). The shape of the `IResponse` is here:

```
export interface IResponse {
    value: string
    normAnswer: INormAnswer[];
    isCorrect: boolean
    isSelectedMistake: boolean
    count: number
    teams: Array<IResponseTeam>
}

export interface IResponseTeam {
    team: string
    id: string
    confidence: ConfidenceLevel
}
```

`IResponse` contains all normalized answers, the teams that have selected them, the number of times they've been selected. As players answer the question, this object is updated on the backend immediately so that student's answers aren't lost in the event that `host` crashes. The `IResponse` object is read on refresh for `host`. 






