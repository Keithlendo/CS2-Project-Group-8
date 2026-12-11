# Project Proposal

## Project Title: MathXY

## Problem Statement:

Students stuck on algebra or geometry homework need someone to
walk them through it, not just hand them the answer.

- **Algebra** – "Solve for x: 2x + 5 = 13", "Factor x² − 9"
- **Geometry** – "Area of triangle (0,0), (4,0), (2,3)?",
  "Are these lines parallel?"

The problem is, most tools just spit out a number.  You still
don't know *why* x = 4. Geometry is worse because a calculator
can't even try.

Existing options either give bare answers, hallucinate steps,
or want your email and a credit card.

Students’ inability to understand math lectures is one of the major reasons to why many Filipino and students all around the world struggle with mathematics (Anqui-Laja & Laja, 2022).

Specifically, in our case Algebra and Geometry. Algebra is known as difficult subject because they fail to analyze and understand symbols and correct syntax (Gunawardena, 2009).

Geometry is also considered hard because students find it difficult to identify variables and apply logic to problems (Fulshear, 2026).

References:
Anqui-Laja, A. & Laja, L. (2022). The Causes of Failure in Basic Mathematics at the College Stage. Psychology and Education: A Multidisciplinary Journal, 5(9), 1-8. http://doi.org/10.5281/zenodo.7352857

Gunawardena, E. (2009). Is algebra really difficult for all students? https://www.researchgate.net/publication/41119129_Is_algebra_really_difficult_for_all_students

Fulshear (2026, March 3). Why do students struggle in Geometry? https://www.mathnasium.com/math-centers/fulshear/news/why-do-students-struggle-geometry

## Project Objectives:

Build a free, accessible learning tool that helps students overcome difficulties in algebra and geometry by providing clear, step-by-step explanations and visual diagrams for visual learners rather than just final answers that students get confused with.

Integrate LLM API architecture
Cover grade 7 to 1st year of college math
Provide step by step explanation
Enable interactive AI chat
Generate dynamic visual diagrams
Maintain high accesability

## Features:

What we built: A free Python-based AI that takes a plain
algebra or geometry question and shows every step. No sign-up,
no subscription.

- Solve algebra problems (equations, factoring, simplification)
- Solve geometry problems (area, distance, angles, intersections)
- Show every step, not just the final answer
- Keep it free and simple, no sign-up required

- A simple interface (CLI or web) instead of raw terminal input
- Step-by-step explanations for factoring and solving equations
- Drawing geometry shapes so you can *see* the triangle/line
- Saving past questions so you can review them later
- Supporting more problem types (quadratics, circles, etc.)

## Inputs:

Text typed into the terminal (or web form once that's done).
It should handle things like "solve 2x + 5 = 13",
"factor x^2 - 9", "area of triangle with points
(0,0), (4,0), (2,3)", or "are the lines y = 2x + 1
and y = 2x - 3 parallel?"

## Outputs:

For each question, it prints the steps, then the answer.
For geometry, it also draws the shape using matplotlib
and shows the coordinates of any intersection points.
