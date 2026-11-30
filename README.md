# My Course · ALE starter

This starter contains one **Getting Started** module, one editable Markdown
reading, and one assessment with true/false, multiple-choice, short-answer, and
applied-problem questions. Copy these files to the
root of your own private GitHub repository.

```text
course.json
README.md
modules/
  getting_started/
    reading.md
    assessments/
      getting_started.yaml
```

## Customize course information

In `course.json`, change `title` and `subject` to describe your course. The
`id` is ALE's course identifier. Use a short, lowercase ID with underscores
and keep it stable after registration. If you load multiple courses into one
ALE catalog, give each manifest a distinct ID. Course Manager assigns its own
unique internal ID. Keep `published` set to `false` for starter content.

## Edit the reading and assessment

Open `modules/getting_started/reading.md`. Its first section, enclosed by
`---`, is YAML front matter. Edit `title`, `assessment_topics`, and the Markdown
body to describe your material. Keep the reading `id` aligned with
`lecture_id` in its YAML assessment. Assessment references in `requirements`
are relative to the module directory.

Update the assessment YAML to reflect the reading. True/false variants cite an
exact trusted statement and supply a Boolean answer. Multiple-choice variants
cite an exact trusted truth, supply the correct answer, and link each
distractor to a listed misconception. Short-answer and applied-problem entries
include a model answer and refer to a bank topic. The applied problem uses a
text response. Keep names in the reading's `assessment_topics` aligned with
the assessment's topic names. Change the desired question counts in
`course.json` under `assessment_format` when you expand the assessment.

## Create and order modules

1. Create a directory such as `modules/first_topic/` with one Markdown reading.
   Use a unique reading ID and set its numeric `order` in the front matter.
2. If the module has an assessment, place its YAML in the module's
   `assessments/` directory. Set `lecture_id` to the reading ID and add a matching
   `assessment` requirement and relative path in the reading.
3. Add the new directory ID to the `modules` array in `course.json`. The
   manifest controls module sequence. ALE sorts topics by numeric reading
   `order`, so use spaced values such as 10, 20, and 30.

## Register, update, and preview

In GitHub, install the Course Manager App for **Only select repositories** and
select your private repository. In Course Manager, choose **Register course**,
refresh the repository list after authorizing access, and select your
repository. Commit later edits to the default branch and choose **Update
course**. If validation succeeds, **Preview course** shows the new reading.
Failed updates retain the last valid snapshot.
