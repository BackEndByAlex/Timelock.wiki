**Sprint Backlog v4 – Reflection**
> During the latest sprint, I have updated the verification code flow so that the user now receives a one-time code that is valid for 15 minutes, instead of a new code being generated at each login. I have also refactored the project by dividing all logic into small, well-defined modules: each function has its own file, and related functions are grouped in common folders. The same structure has been introduced in `services` for all API calls as well as separated function files where auth and password API are in different folders. Routing has been reorganized so that each function category—for example authentication, password management and feedback—has its own router file, and these are now collected in a main router (`pageRoutes.js`). Finally, I have integrated test automation in the CI pipeline, with 4–7 unit and integration tests per microservice.
>
> Also during the week I have created the week's post iteration, updated product backlog, test specification, risk list, architecture and finally participated in standup and group work.

[:white_check_mark:](/Testing/Test-report) - completed

:x: - not completed

#### Time Report
<table>
<tr>
<th align="center">Task</th>
<th>Requirement</th>
<th>Test Status</th>
<th>Estimated Time</th>
<th>Actual Time</th>
</tr>
<tr>
<td align="center">Quality assurance</td>
<td>Complete QA (Quality assurance). Document any bugs found at this stage and fix</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>16</td>
<td>16</td>
</tr>
<tr>
<td>Code refactor</td>
<td>Start restructuring functions and folders for easier understanding auth-service password-service</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>2</td>
<td>4</td>
</tr>
<tr>
<td align="center">New sprint backlog</td>
<td>Iteration 8</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">Product backlog</td>
<td>Continue</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">Test specification</td>
<td>Complete</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">Create</td>
<td>Test report 6 - Iteration 7</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td align="center">Risk list</td>
<td>Complete</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td align="center">Architecture</td>
<td>Complete</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>2</td>
<td>1</td>
</tr>
<tr>
<td align="center">Standup</td>
<td>Participate/Discuss</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>2</td>
<td>4</td>
</tr>
<tr>
<td>Group work Present</td>
<td>
* Demonstrate your projects (finished application, documentation) to each other
* Plan for the group presentation next week
* Answer this week's examination questions
</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>6</td>
<td>6</td>
</tr>
<tr>
<td>Design</td>
<td>Start, a well-developed design via Figma</td>
<td>
[:white_check_mark:](/Testing/Test-report)
</td>
<td>5</td>
<td>5</td>
</tr>
<tr>
<td align="center">
</td>
<td>
</td>
<td>**Sum**</td>
<td>**38**</td>
<td>**42**</td>
</tr>
<tr>
<td align="center">
</td>
<td>Time since previous iteration</td>
<td>
</td>
<td>268</td>
<td>284</td>
</tr>
<tr>
<td align="center">
</td>
<td>**Total time in project**</td>
<td>
</td>
<td>**306**</td>
<td>**326**</td>
</tr>
</table>