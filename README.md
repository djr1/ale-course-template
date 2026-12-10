# ALE course starter

This template contains a **Getting Started** lecture and a matching assessment
bank. Use it to create a private GitHub repository through Course Manager's
**Set up a new repository** workflow.

```text
README.md
modules/
  getting_started/
    getting_started.md
    assessments/
      getting_started.yaml
```

## Edit lectures and assessments

Each module has its own directory under `modules/`. Put one Markdown lecture
in that directory and use the directory name as the lecture's filename stem.
For example, use `modules/first_topic/first_topic.md` for a module named
`first_topic`.

Edit the lecture's YAML front matter between the two `---` lines and write the
student-facing text below it. Give each lecture a unique, stable `id`, a
`title`, and a numeric `order`. ALE uses `order` to display topics. Values such
as 10, 20, and 30 leave room to insert another topic later.

For an assessed lecture, place a matching YAML file in the module's
`assessments/` directory. Set the bank's `lecture_id` to the lecture's `id`,
match the lecture's `assessment_topics` to the topic names in the bank, and
link the bank with an `assessment` requirement in the front matter. The
`ref` is relative to the module directory, such as
`assessments/first_topic.yaml`.

Revise the bank whenever the lecture changes. True/false variants cite an
exact trusted statement and supply a Boolean answer. Multiple-choice variants
cite an exact trusted truth and link each distractor to a listed misconception.
Short-answer and applied-problem entries include a model answer and refer to a
topic in the bank. The starter applied problem uses a text response.

## Register, update, and preview

1. In Course Manager, enter your course name, subject, and optional course
   number, then choose **Set up a new repository** and create a private
   repository from the template.
2. In the Course Manager GitHub App installation, choose **Only select
   repositories** and grant access to the new repository. Return to Course
   Manager, refresh the repository list, select your repository, and finish
   registration.
3. Commit material changes to your repository's default branch. In Course
   Manager, choose **Update course** to fetch and validate those changes with
   ALE, then choose **Preview course** to review the result. If validation
   fails, the previous validated version stays available.

## Course configuration and publication

Course Manager creates and maintains `course.json` in shared ALE storage
alongside the validated course files. That configuration holds the course ID,
metadata, module list, assessment question counts, and publication setting.
Updating from GitHub preserves the shared configuration.

New courses start private and include the `getting_started` module. The
default assessment uses one true/false, one multiple-choice, and one
short-answer question. The bank also includes an applied problem for courses
configured to use that question type.

Coordinate with your ALE administrator to add or reorder modules in the
shared configuration, change assessment counts, or publish the course.
Course Manager currently supports registration, updates, and private previews,
with no faculty controls for those configuration changes or publication.
ALE uses the shared publication setting to determine which courses students
can access.
