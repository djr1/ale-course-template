---
id: getting_started
title: Welcome to Your New Course
order: 10
assessment_topics:
  - Customizing and extending an ALE course
requirements:
  - type: viewed
  - type: assessment
    ref: assessments/getting_started.yaml
---

# Welcome to Your New Course

This reading is part of the **Getting Started** module. Use it to introduce
your course, set expectations, and show students how to begin. Replace this
paragraph with a brief welcome that explains what students will learn and
why it matters.

## Customize this reading

Edit the Markdown below the front matter at the top of this file. Use short
sections, meaningful headings, and examples appropriate for your students.
Update the front matter title to match your new reading. Keep the reading ID
stable and update the assessment topics and linked YAML when the content
changes. Revise the questions and reference answers so the assessment tests
material taught in the updated reading.

## Develop an additional module

Create a new directory under `modules/` using a simple, unique ID such as
`first_topic`. Give the module its own Markdown reading with YAML front matter
and, if needed, an assessment under its `assessments/` subdirectory. Use the
reading ID as the assessment's `lecture_id`, and link the YAML from the
reading's `requirements`.

Add the new directory ID to the `modules` array in `course.json` so ALE can
discover it. The manifest lists modules in course order. The reading's numeric
`order` controls topic display order, so use values such as 10, 20, and 30 to
leave room for future readings.

After committing your changes to your private repository, open Course Manager
and choose **Update course**. Use **Preview course** to review the validated
reading.
