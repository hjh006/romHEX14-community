# Learning ECU calibration in RX14

This is a discussion preview of the course and file guide already built for [#66](https://github.com/ctabuyo/romHEX14-community/pull/66). Both are available in the same build. They are outside the six focused pull requests.

The idea is to help more people learn ECU calibration. A beginner can practice reading a table, explain what a change means, and check their work before touching a real project. The lessons and the earlier screenshots below are in Simplified Chinese. The curriculum still needs translation and subject-matter review.

## 1. Offline course

Open **Help → ECU Training**. The 26 lessons include a practice table, self-checks, a simulated write and interruption exercise, and six case assessments. The practice table uses sample values. No ECU connection is needed.

The case below asks the learner to spot a software version mismatch even though a file passed its integrity check.

![A simulated case comparing the controller and file versions](course.png)

[Course](../../src/traininglessons.h) · [Advanced lessons](../../src/trainingadvanced.inc) · [Practice table](../../src/traininglab.cpp) · [Cases](../../src/trainingcases.cpp)

## 2. Guide for the current file

Open a **copy of a sample project** and choose **Help → Guide for the Current File**. The six steps cover locating a map, reading a cell, using the 3D view, checking the original, reading differences and locating edit controls. Practice changes in the offline table. The normal editor and its autosave settings still apply to open projects.

This example shows the guide above the editor while the learner checks coordinates and values on a synthetic map.

![Step three on a synthetic calibration map](guide.png)

[Guide](../../src/trainingguide.cpp) · [Map finder](../../src/traininglocator.cpp) · [Course window](../../src/trainingdialog.cpp)

## Trying the preview

Use the [community build instructions](../../README.md#building-from-source) on the branch `preview/ecu-learning-and-guide`. Build it in a separate directory. No changes to an existing installation are needed.

I would welcome feedback on whether the lessons should be distributed separately and which parts of the in-editor guide would be useful in RX14.
