
***

# Test Quality of Requirements (Static testing)

### There are 2 kinds of requirement:
#### Functional requirement:
#####	what the machine should do:
* input
* output
* interface
* response to events

#####	criteria:
* completeness
_all requirement are documented_
* consistency
_no conflict between requirements_
* precision
_no ambiguity in requirement_

#### Quality requirement
#####	quality of which is delivers:
* performance
* real-time
* reliability
* usability / visual appeal
* security
* ability to change
_code quality.._

### Reference:
**Requirement must be**

1. Completeness

2. Unambiguity

3. Testable


### Testing Techniques used for Static Testing
#### Informal Review
•	Not follow any process
#### Technical Review:
•	A team
o	Requirement Spec
#### Walkthrough
•	Author of Work product explains and participants can ask questions
#### Inspection
•	Following checklist
 

# Test Strategy

## I. Test plan identifier

### 1. Introduction (scope, risks, and objectives)

Early planning has a number of advantages. It provides, for example, time
to do a proper planning job, adequate time to include the stakeholders, early
visibility of potential problems, and means of influencing the development
plan (e.g., to develop in a sequence that expedites testing).
The test planning activities must first of all aim at setting the scene for the
testing assignment for the actors in accordance with the framework. The test
planning for a test level must verify the mission and define the objectives—
that is the goal or purpose, for the testing assignment. Based on this the more
detailed planning can take place.

### 2. Test item(s) (test object(s))

#### 2.1 Test level **Component testing**

#### 2.2 Test basis

* Requirements
* Detailed design
* Code

#### 2.3 Coverage items
* Statements
* Decisions
* Conditions

### 3. Features to be tested( Test Conditions)

**The example here is based on the EuroBonus scheme of StarAlliance. This short description is taken from the SAS Web site:**

_There are 3 member levels: Basis, Silver, Gold._
_Your member level is determined by the number of Basis Points you earn within your_
_personal 12-months period. You will automatically be upgraded to Silver Member if you_
_earn 20.000 Basis Points during your earning period._
_If you earn 50.000 Basis Points in the period, you become a Gold Member. The earning_
_period runs from the first day in the joining month and 12 months forward._

**Some of the test conditions that which can be extracted from this are:**

1) When the sum of basis points is less than 20.000, the member status is
Basis.

2) When the sum of basis points is equal to or greater than 20.000, the
member level is set to Silver.

3) When the sum of basis points is equal to or greater than 50.000, the
member level is set to Gold.

There are many more—and just as many questions to be posed!

### 4. Features not to be tested

### 5. Approach (targets, test type, techniques, templates)

**The approach must at least cover:**

 The test methods and test techniques to use

 The structure of the test specification to be produced and used

 The tools to be used

 The interface with configuration management

 Measurements to collect

 Important constraints, such as availability or “fixed” deadline

**for the testing we are planning for.**

**First of all, the test object determines the method:**

 If the test object is something that can be read or looked at, the
method is static test—the specific choice of static test type(s) depends
on the criticality of the object.

 If the test object is executable software, the method is dynamic test.

### 6. Item pass/fail criteria (exit criteria including coverage criteria)

**Completion criteria for the test may be specified as follows:**

 Specified coverage has been achieved

 Specified number of failures found per test effort has been achieved

 No known serious faults

 The benefits of the system are bigger than known problems

**Examples of combinations of completion criteria for each of the test levels**
**may be:**

**Component testing**

 100% statement coverage

 95% decision coverage

 No known faults

**Integration testing (both for components and systems)**

 90% parameter coverage

 60% interface coverage

 No known faults

**System testing**

 90% requirement coverage

 100% equivalence class coverage for specific requirements

 No known failures of criticality 1 or 2

 Stable number of failures per test hour for more than 20
test hours

**Acceptance testing**

 100% business procedure coverage

 No known failures of criticality 1

### 7. Suspension criteria and resumption requirements

### 8. Test deliverables (work products)
Typical deliveries or work products from a test level are:

 Level test plan(s)

 Test specification(s): The work with the specification of the test groups, the test conditions, the
test cases, and the test procedures are highly iterative

 Test environment(s)

 Test logs and journals

 Test reports

### 9. Testing tasks (analysis, design, implementation, execution, evaluation, reporting, and closure; all broken down into more detailed activities in an appropriate work break down structure)

#### 9.1 Scoping the Test Effort

We have three mutually dependent parameters that we as testers need to
balance. In fact, for everything we do, we need to balance these parameters,
but here we’ll look at them from a tester’s view point.
The parameters are:

* Time: The available calendar time
* Resources: The available people and tools
* Quality: The quality of the testing

####  9.2 Work Breakdown Structure


### 10. Environmental needs

####  11 Defining Test Roles

### 11.1 Responsibilities

#### 11.2 Staffing and training needs (Resource Selection)

### 12. Risks and contingencies

#### 12.1  Risk Estimation

##### 12.1.1 Project Risks estimation:

See kinds of risks in https://en.wikipedia.org/wiki/Risk-based_testing

##### 12.1.2 Test Risks Estimation

TST-058-Testing Risks (E)

### 13 Test Estimation

Estimation is a prediction of how much time it takes to perform an activity.

#### 13.1 The Estimation Process

1. Define the purpose of the estimation—Is this estimation the first
approach, for a proposal, or for detailed planning?

2. Plan the estimating task—Estimation is not a two-minute task; set
sufficient time aside for it.

3. Write down the basis for the estimation—Here the scope and the
size of the work are determined, and all factors that may influence
the estimates are registered. This includes factors related to the
nature of the processes we are working by, the nature of the project
we are working in, the people we are working with, and any risks
we are facing.

4. Break down the work—This is the work breakdown (i.e., the listing
of all the tasks to estimate). Do this as well as possible in relation to
the purpose.

5. Estimate—Use more than one technique as appropriate.

6. Compare with reality and reestimate—This is the ongoing monitoring
and control of how the work that we have estimated is actually going.


#### 13.2 Estimation Techniques

The following estimation techniques are the most used and an expression of
the best practice within estimation.

 FIA (finger in the air) or best guess

 Experience-based estimation

 Analogies and experts

 Delphi technique

 Three-point estimation (successive calculation)

 Model-based estimation

 Function points

 Test points

 Percentage distribution

##### 13.2.1 Estimation; Delphi Technique

 Each member of the group gives an estimate.

 The group is informed about the average and distribution of the estimates.

 Those giving estimates in the lower quartile and in the upper
quartile are asked to tell the rest of the group why their estimates
were as they were.

 The group estimates again—this time taking the previous result and
the provided arguments for the “extreme” estimates into account.

 This may continue two, three, four, or more times until the variation
in the estimates is sufficiently small.

##### 13.2.2 Estimation; Three-Point Estimation

Vo = most optimistic; Vs = most likely; Vp = most pessimistic; and Vm = mean

We can use the approximated formula to derive:

**Vm = (Vo + 3*Vs + Vp) / 5**

**S = (Vp – Vo) / 5 (the standard deviation)**

**For the 5% interval the formulas are:**

**5%: Vm – 2S 95%: Vm + 2S**

`Let us say that for a testing task we have reckoned:`

`Vo = 70 hours Vs = 80 hours Vp = 110 hours`

`We calculate:`

`Vm = (Vo + 3*Vs + Vp)/5 = (70 + 3*80 + 110)/5 = 84`

`S = (Vp – Vo)/5 = (110 – 70)/5 = 8`

`The upper value in the 95% interval = 84 + 2 * 8 = 100`

`Therefore if we want to be 95% sure that we’ll finish in time our estimate for`

`the given task should be 100 hours.`


### 14 Test Schedule

Estimation is input to the scheduling. Only in that activity will we transform
the estimated hours into dates.

#### 14.1 Producing the Schedule

Risk analysis may be used to prioritize the
testing for the scheduling: the higher the risk, the more time for testing and
the earlier the scheduled start of the testing task



## II. Test plan approvals

The level test plan produced and maintained in this process is input to
all the other detailed test processes. They all have the level test plan as their
reference point for information and decisions.


## III. Project Management Plan


## IV. Test plan Control

### 1. Activities in Test Control

Measurements are collected in the test monitoring activities for all the
detailed activities in the test processes, and these measurements are analyzed
to understand and follow the actual progress of the planned test activities and
the resulting coverage


### 2. Metrics for Test Planning and Control

 Number of tasks commenced over time

 Task completion percentage over time

 Number of tasks completed over time

 Time spent on each task over time

