# University Advising Ontology KBS

This project implements a small ontology-based Knowledge-Based System (KBS) for university advising. It models students, courses, and prerequisites, then performs inference to determine course eligibility and recommendations.

## Ontology
**Concepts**
- Student
- Course

**Relationships**
- requires(Course → Course)
- completed(Student → Course)
- eligibleFor(Student → Course) (inferred)

## Inference Logic
A student is eligible for a course if all prerequisite courses have been completed. Missing prerequisites are returned when eligibility fails.

## How to Run
Open the notebook and run all cells from top to bottom.

## Tests
Unit tests are included using Python’s unittest module and run in the final notebook cell.

## Example Output
Alice → Machine Learning  
Eligible: True  
Missing prerequisites: set()

## Repository Structure
