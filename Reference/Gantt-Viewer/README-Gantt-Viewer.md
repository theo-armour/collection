# Gantt Viewer

A small Gantt chart viewer, a beginner's guide to Gantt charts, and a draft timeline for the collection project. Everything here is a plain HTML or JSON file: nothing to install, and it runs on GitHub Pages or straight from a local folder.

## Start here

* [Gantt Viewer](index.html): draws a chart from a JSON file of tasks
* [Gantt Kickstarter](gantt-kickstarter.html): what a Gantt chart is, the vocabulary, and how AI is changing the way charts get made

## Files

| File | What it is |
| --- | --- |
| [index.html](index.html) | The viewer. One file, no libraries. Loads `collection-project.json` when it opens |
| [gantt-kickstarter.html](gantt-kickstarter.html) | The guide: a labeled example chart, the four kinds of dependency, a glossary, and further reading |
| [collection-project.json](collection-project.json) | A draft timeline for the collection project, shown when the viewer opens. See the caution below |
| [data.json](data.json) | A six-task sample |
| [AI in Gantt Charts.md](AI%20in%20Gantt%20Charts.md) | The Gemini conversation (December 2026) that the guide's AI section summarizes |

## Using the viewer

* Open [index.html](index.html). It shows the draft collection timeline in `collection-project.json`.
* **📂 Open JSON** shows any other task file, such as the sample in `data.json`.
* **💾 Export JSON** downloads the tasks on screen, under the name of the file they came from.
* Hover over a bar to see its dates and percent done.

The chart shows one row per task, a darker fill for progress, arrows for dependencies, one column per week (labeled with the date of its Monday), and a dashed red line for today. It is a viewer only: to change a task, edit the JSON file.

## Data format

A task file is a flat JSON array. Each task looks like this:

```json
{ "id": "plan", "name": "Plan the project", "start": "2026-12-01", "end": "2026-12-05", "progress": 100, "dependencies": [] }
```

* `id`: a short unique name, used by other tasks' `dependencies`
* `name`: the label shown on the left
* `start`, `end`: dates as `YYYY-MM-DD`. The end date is included in the bar
* `progress`: percent done, 0 to 100
* `dependencies`: the ids this task waits for, as an array (`["a", "b"]`) or a string (`"a, b"`). An unknown id is skipped

Extra fields are allowed and ignored. `collection-project.json` uses a `note` field to record where each date came from.

## The collection timeline is a draft

[collection-project.json](collection-project.json) is a sketch for discussion, not a schedule or a commitment. Its early dates come from the files in this repo. Every task whose name starts with `~` has guessed dates, and each task's `note` says which parts are guesses. The real dates depend on the archivist's assessment.

## Changelog

### 2026-12-07

* Added the viewer, the kickstarter guide, the sample data, and the draft collection timeline
* Added this README
* The chart now has one column per week, not per day, so a two-year timeline fits in a few screens
* Export now saves under the name of the loaded file, not always `data.json`
* The viewer now opens the draft collection timeline by default, not the sample
* Applied published processing rates to the draft collection timeline: the scale-up bar now ends 2028-09-15, not 2027-12-17. The arithmetic is in each task's `note`, and the rates are in [Managing the Project](../Managing-the-Project.md)
