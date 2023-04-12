## Table of Contents

1. Team Names and Project Abstract
2. Project Description
3. User Stories and Design Diagrams
    * User Stories
    * Design Diagrams: Level 0, Level 1 and Level 2 
    * Description of the Diagrams: including conventions and a brief description of the purpose of each component.
4. Project Tasks and Timeline
    * Task List
    * Timeline
    * Effort Matrix

5. PPT Slideshow (includes ABET Concerns)
6. Self-Assessment Essays
7. Professional Biographies
8. Budget 
    * expenses to date or statement that there have not been any.
    * show monetary value of donated items and donation sources.
9. Appendix
    * Code Repository
    * Fall Project Work

## 1. Team Names and Project Abstract

### Members
* Jackson Hacker, contributor
* Baru Yogesh, contributor
* Badri Vellambi, professor

### Project Abstract
When someone orders pizza for a group, they usually order cheese and pepperoni pizzas because they know that no one will complain. Our application seeks to go beyond, and empower users to be satisfied by the pizza that they will love instead of settling for the basics. Users can create groups, and members select what pizza toppings they prefer. With these preferences, an algorithm generate pizza orders that have portions for everyone that has toppings every user likes. 


## 2. Project Description

We will be completely redesigning a proof-of-concept mobile app that calculates ideal pizza orders for large groups of people based on their preferred topping choices. This app will be much more polished than the previous iteration, completely revamping the front-end and back-end from the ground-up. Orders will be calculated by performing a set-matching algorithm on all users' sets of preferred toppings to select an ideal order.

## 3. User Stories and Design Diagrams

### User Stories

* As an event organizer, I want to be able to make pizza orders with the most accurate topping selection so that my event guests can have a pizza that they enjoy the most.

* As an event organizer, I want the ability to calculate exactly how much pizza is needed, so I do not order a surplus of pizza or not enough pizza.

* As a pizza store, I want to be able to create pizzas that customers will enjoy the most so that they are the most satisfied with our products.

* As an eventgoer, I want to be sure that I am able to enjoy food consistent with my individual preferences so that I am not stuck with generic choices.

* As an eventgoer, I want to able to have food that I enjoy eating at events so that I can enjoy the events even more.

### Design Diagrams

* [Level 0](https://github.com/jacksonhack/SeniorDesign/blob/main/Design_Diagrams/Design%20D0/Design%20D0.jpg)
* [Level 1](https://github.com/jacksonhack/SeniorDesign/blob/main/Design_Diagrams/Design%20D1/Design%20D1.jpg)
* [Level 2](https://github.com/jacksonhack/SeniorDesign/blob/main/Design_Diagrams/Design%20D2/Design%20D2.png)

Description:

## 4. Project Tasks and Timeline

### Task List

|No.     | Task                                                                                                                                             | Category              | Assigned To 
|:---    | :---                                                                                                                                             | :---                  | :---        
|1       | Research the original front-end implementation of what2pizza, identifying the components and frameworks                                          | Research              | Jackson
|2       | Research the original back-end implementation of what2pizza, identifying the components and frameworks                                           | Research              | Baru
|3       | Explore alternative front-end frameworks and decide on one to move forward with using                                                            | Research              | Jackson
|4       | Explore alternative back-end frameworks and decide on one to move forward with using                                                             | Research              | Baru
|5       | Research relevant set matching algorithms that can be used for pizza-sharing (stable marriage, etc.)                                             | Research              | Jackson
|6       | Design/Implement and test algorithm for optimal pizza topping sharing/matching                                                                   | Design                | Jackson
|7       | Design UI mockups for mobile app screens (and flow diagram between them)                                                                         | Design                | Jackson
|8       | Develop mobile app screens according to designs                                                                                                  | Front-End Development | Jackson
|9       | Develop functionality to make appropriate calls to back-end API from mobile app                                                                  | Front-End Development | Jackson
|10      | Develop REST server that serves user logins, room making, pizza generation, etc | Back-End Development | Baru
|11      | Develop "room" functionality where an organizer can create a room and other users can join through a websocket connection | Back-End Development | Baru
|12      | Implement set matching algorithm for pizza generation after completing research | Back-End Development | Baru
|13      | Implement user profile feature where users can create accounts for storing pizza preferences | Back-End Development | Baru
|14      | Test matching algorithm with unit testing | Testing | Baru
|15      | Assess app quality by using the first draft and documenting the experience | Testing | Baru & Jackson
|16      | Revise product after self-review, working towards the next draft | Revisions | Baru & Jackson 

### Timeline

Task | Start Date | End Date | Duration
-- | -- | -- | --
Research the original front-end implementation of what2pizza | 11/7/2022 | 11/14/2022 | 1 week
Research the original back-end implementation of what2pizza | 11/7/2022 | 11/14/2022 | 1 week
Explore alternative front-end frameworks and decide which to use | 11/14/2022 | 11/21/2022 | 1 week
Explore alternative back-end frameworks and decide which to use | 11/14/2022 | 11/21/2022 | 1 week
Research set matching algorithms | 11/21/2022 | 12/5/2022 | 2 weeks
Design UI Wireframes | 11/28/2022 | 12/5/2022 | 1 week
Design/Implement matching algorithm | 1/9/2023 | 1/16/2022 | 2 weeks
Develop mobile app screens | 1/16/2023 | 1/30/2023 | 2 weeks
Develop back-end REST server | 1/16/2023 | 1/30/2023 | 2 weeks
Develop functionality to make API calls to back-end server | 1/30/2023 | 2/6/2023 | 1 week
Develop "room" functionality | 1/30/2023 | 2/6/2023 | 1 week
Refine flow of app | 2/6/2023 | 2/13/2023 | 1 week
Implement set matching algorithm in back-end | 2/6/2023 | 2/13/2023 | 1 week
Implement user login service | 2/13/2023 | 2/20/2023 | 1 week
Implement unit tests for set matching algorithm | 2/20/2023 | 2/27/2023 | 1 week
Assess first iteration and document improvements | 2/20/2023 | 2/27/2023 | 1 week
Implement unit tests for front-end | 2/27/2023 | 3/6/2023 | 1 week
Revise product and implement improvements | 3/6/2023 | ? | ? weeks

### Effort Matrix

Task | % Jackson | % Baru
-- | -- | --
Research the original front-end implementation of what2pizza | 100% | 0%
Research the original back-end implementation of what2pizza | 0% | 100%
Explore alternative front-end frameworks | 100% | 0%
Explore alternative back-end frameworks | 0% | 100%
Research set matching algorithms | 50% | 50%
Design/Implement set matching algorithm | 50% | 50%
Design UI wireframes | 100% | 0%
Develop mobile app screens | 100% | 0%
Develop functionality to make API calls to back-end | 100% | 0%
Develop back-end REST server | 0% | 100%
Develop "room" functionality | 0% | 100%
Implement set matching algorithm in back-end | 30% | 70%
Implement user login service | 0% | 100%
Complete set matching unit tests | 30% | 70%
Assess first draft and document user experience | 50% | 50%
Revise product and self-review | 50% | 50%

## PPT Slideshow (includes ABET Concerns)

[Presentation](https://docs.google.com/presentation/d/1B06qbor9_bPioSsB10WYm6eyZpUw-Sr5KQp6fS3P4Nk/edit?usp=sharing)

## 6. Self-Assessment Essays

### Fall Individual Capstone Assessments
[Jackson Fall Assessment](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%203-%20Contract%20and%20Assessments/Jackson%20Hacker%20Individual%20Capstone%20Assessment.docx)

[Baru Fall Assessment](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%203-%20Contract%20and%20Assessments/Baru%20Yogesh%20Individual%20Capstone%20Assessment.pdf)

### Spring Essays
TBD

## 7. Professional Biographies

[Jackson Hacker](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%201-%20Biographies/JacksonHackerBio.md)

[Baru Yogesh](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%201-%20Biographies/BaruYogeshBio.md)

## 8. Budget

No Budget Needed- Free software tools being used.

## 9. Appendix
### [Front-End Code Repository](https://github.com/jacksonhack/mypi-mobile)
### [Back-End Code Repository](https://github.com/BaruYogesh/mypi_algo)

### Fall Project Work

[Professional Biographies](https://github.com/jacksonhack/SeniorDesign/tree/main/Weekly%20Assignments/Week%201-%20Biographies)

[Team Contracts and Personal Assessments](https://github.com/jacksonhack/SeniorDesign/tree/main/Weekly%20Assignments/Week%203-%20Contract%20and%20Assessments)

[Software Design Diagrams](https://github.com/jacksonhack/SeniorDesign/tree/main/Design_Diagrams)

[Task List](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%205-%20Task%20List/Task%20List.md)

[Milestones, Timeline, and Effort Matrix](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%206-%20Milestones%2C%20Timeline%2C%20Effort%20Matrix/Milestones_Timeline_EffortMatrix.md)

[Project Constrain Essay](https://github.com/jacksonhack/SeniorDesign/blob/main/Weekly%20Assignments/Week%207-%20Constraint%20Essay/Project%20Constraints.md)

[Fall Project Presentation](https://docs.google.com/presentation/d/1B06qbor9_bPioSsB10WYm6eyZpUw-Sr5KQp6fS3P4Nk/edit#slide=id.g1786666ca2d_0_273)



