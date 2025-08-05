# Oracle PL/SQL Coding Standards

## Page 1

This document is to help with coding and readability of Oracle scripts. The code not only has to work, 
but it also needs to be readable so that another team member can understand it without you being 
there to explain it to them. 
To enable database developers on the same team to read one another’s code more easily, and to 
have consistency in the code produced and to be maintained, a set of coding guidelines and 
standards is provided. 
The level of specifics contained in a coding standard should be fairly strict. While this may seem to be 
a burden during the development process, the people who do maintenance down the line will 
appreciate adherence to the standards. 
Why have standards? 
Clearer Understanding 
Whether you are amending an existing program or writing something new, clearly structured code 
that tells you what kind of object you are dealing with and how it fits into the structure can do some of 
the thinking for you. 
Bugs that were hidden in a cryptic jumble can just leap out at you when the code is laid out logically. 
Often when facing a debugging problem in poorly maintained code, the first step is to straighten out 
the layout, allowing you to see how it can be rationalised. Often just understanding what the code 
means is halfway to solving a programming problem. Clearly, not understanding what you are 
working on is likely to prove a hindrance to efficient programming. Like those "De-clutter Your Life" 
makeover shows on TV, the result is a more efficient, pleasant and relaxing place to be, where you 
can easily reach for the things you need without tripping over the toaster. So THAT’s the structure, 
you think as you see it in its new untangled format. This is called refactoring and it should be carried 
out ruthlessly. 
Better Code 
Simply using clear names for objects, and laying out code so that the structure is easy to follow, 
should reduce spaghetti code and result in better-structured modules. It will be easier for others to 
see how the code works, and therefore modify it as necessary without increasing software entropy, 
which occurs when the originally intended design of a module is eroded by subsequent changes. The 
entropy accelerates as the code becomes harder to understand. You don't have time to figure out 
how all the sprawling loops and confusing variables interact with each other, so you paste in another 
ELSIF and hope for the best. Eventually it becomes impossible for anyone to figure out with any 
confidence how the code really works and you have what is known as a legacy system or third party 
application. 
Fewer decisions to make 
Having guidelines to follow means that there are some decisions that you do not have to make. 
Naming objects, for example, becomes simpler. You also do not have to justify, argue and defend 
every decision you make. 
 
 


---

## Page 2

Easier to use 
Everyone should find it easier to navigate around the database, construct queries that work as 
expected and use shared utilities, if they are built and named in a consistent way. 
Easier Maintenance 
Maintenance programming becomes easier since the code is easier to predict, read and modify. 
Changes are easier to implement and are more likely to work first time, making them faster and 
cheaper. 
Coding Principles 
 
Code must be readable to be maintained. 
 
Platform-specific code should be avoided except where absolutely necessary. 
 
Reusable objects should be employed wherever possible. 
Capitalization 
All built-in and reserved keywords and subprograms (e.g. packaged functions and procedures) are 
written in upper case. Application-specific identifiers are written in lower case to make it easier to 
identify the different components. 
Names and Word Separators 
Object identifiers have to be self-explanatory; display_full_call_stack is to be preferred to disp_fl_cl_stck or 
something along these lines. If abbreviations have to be used because the identifiers are otherwise 
too long, stick to standard abbreviations (e.g. the ones already present in the data dictionary: “tab” for 
table, “privs” for privileges, etc.), and do not use the same abbreviation for different purposes. 
File Header 
-- ================================================================== 
-- File Name: < Script name >.sql 
-- Description: Describe the purpose of the object. If necessary, 
--              describe the design of the object at a very high level. 
-- 
-- Input Parameters: 
-- 
-- Output Parameters: 
-- 
-- Error Conditions Raised: 
-- 
-- History 
-- Date     Developer           Description  
-- -------- ------------------- ------------------------------------- 
-- YYYYMMDD 
-- ================================================================== 
The Usefulness Of Headers There are some people who dislike headers or feel that a header is a 
useless burden to place on a developer. I disagree: At no other point in the code are provisions made 
for documenting the overall purpose, logic, and interface of a module. In my opinion, a header is the 
most essential documentation for any piece of stored code. 


---

## Page 3

Initialize Environment 
-- Initialize Environment 
clear screen 
set serveroutput on; 
Formatting Guidelines for PL/SQL code 
These guidelines are provided to give code a generally consistent appearance, including indentation, 
horizontal alignment, and vertical alignment. Adherence to these standards will make code more 
readable and more easily understood when maintenance is necessary. 
Alignment of PL/SQL Operators 
These guidelines enhance the readability of code by adding white space and clarifying complex 
expressions. 
 
**** Arrange series of statements containing similar operators into columns whenever it will not 
cause excessive white space and you have sufficient room to do so. 
Correct: 
  vFirstName := 'Roger'; 
  vLastName  := 'Smith'; 
  vSSN       := 999999999; 
 
Incorrect: 
  vFirstName := 'Roger'; 
  vLastName := 'Smith'; 
  vSSN := 999999999; 
 
Always use parentheses in expressions containing more than one identifier or literal. This 
clarifies code for inexperienced developers who are not familiar with operator precedence and 
helps eliminate the possibility that you’ve overlooked something in your equation. 
Correct: 
  IF (nSSN < 2.5) THEN 
     <statements> 
  END IF; 
Incorrect: 
  IF nSSN < 2.5 THEN 
     <statements> 
  END IF; 
 
 


---

## Page 4

Maximum Line Length 
No single line of code in a PL/SQL component will exceed 120 characters in length. 
Indentation and Alignment 
All code is aligned at the left. Application-specific identifiers in SQL statements (as shown before) and 
blocks in PL/SQL are indented by three (3) spaces: 
DECLARE 
   l_output  VARCHAR2(20) := 'Hello, Oracle!'; 
BEGIN 
   FOR iteration IN 1..10 
   LOOP 
      DBMS_OUTPUT.PUT_LINE(l_output || ' - ' || iteration); 
   END LOOP; 
END; 
 
--Comma separated lists will be ‘stacked’ and aligned as shown below: 
SELECT B 
     , C 
     , SUM(A) 
  FROM TABLE1 
 WHERE B = 5 
 GROUP BY B 
        , C 
Commenting style 
You can avoid a lot of comments if you write self-documenting code. When you do enter comments, 
keep them short and to the point. 
Comment as you code 
Commenting as you go leads to better continuity as you code, as well as programs with fewer bugs. 
By commenting, you are trying to convey to someone else what the program is doing. This always 
clarifies things in your mind. 
Explain why, not how 
Avoid documenting the obvious. If your comments only repeat what is going on in the code, then they 
are just wasting space. Most programmers will understand the basic elements of the language. What 
is useful is to explain why you are doing something. For example do not insult the intelligence of the 
next programmer by commenting the exception handling block as (real example) /* Cope with any 
errors here: */ 
Make comments easy to enter and maintain 
Avoid the tendency to make things look pretty. It takes too long to create as well as to maintain. When 
you change a comment you should not have to reformat all the lines in the comment. For example, 
instead of the following indulgence in text art: 
 


---

## Page 5

/********************************************************+/ 
         / +-----------------------------------------------------+ / 
        / /                                                     / / 
       / /  Main section:                                      / / 
      / /  Added for version 1.23.4 WR 01/02/03               / / 
     / /  Delete all the customers and fire the employees.   / / 
    / /                                                     / / 
   / +-----------------------------------------------------+ / 
  /*********************************************************/ 
just keep it to: 
-- Delete all the customers and fire the employees: 
Use ‘--’ style comments where possible rather than /* ... */. This makes it easier to comment out whole 
sections later on when debugging and is cleaner as it does not require a closing tag. 
If a comment is required, place the comment on the line immediately preceding the line of code. Do 
not append comments to the end of code; if a comment is warranted by the complexity of the code 
and you have used meaningful identifiers, the comment should be complicated enough that you need 
to explain the situation using more than one or two words. 
Correct: 
-- 
-- Determine which students might be in trouble academically. We want 
-- to help them perform better in school. 
-- 
IF (some condition) THEN 
Incorrect: 
IF (some condition) THEN -- who's got bad grades? 
All comments should use proper grammar, punctuation, and spelling. Comments should be complete, 
coherent sentences. 
TIP: Volume Of Comments 
As a general rule, about one-third of your final code should be comments. This figure often varies 
depending on the size and complexity of the code, but is an excellent rule of thumb. 
PL/SQL Indentation 
The most important element in readable code is consistent indentation, which illustrates clearly the 
logic flow of a procedure. 
Consider these blocks of code: 
IF (x < 7) THEN 
IF (y < 0) THEN 
<statements> 
END IF; 
ELSIF (x > 10) THEN 
<statements> 
ELSE 
<statements> 
END IF; 


---

## Page 6

 
 
IF (x < 7) THEN 
   IF (y < 0) THEN 
      <statements> 
   END IF; 
ELSIF (x > 10) THEN 
   <statements> 
ELSE 
   <statements> 
END IF; 
Horizontal alignment in the second block of code makes it much easier to follow, even though it is 
syntactically and functionally identical to the first block of code. 
You should not use more than three or four levels of indentation in any block of code. If this many 
levels of indentation become necessary, consider breaking the code into smaller modules. Too many 
levels of indentation is almost as bad as no indentation at all. 
 Code should always be indented consistently, using three spaces for each level of indentation. 
Variable, type, and constant declarations should all be indented to the first level of indentation. 
Do not use tab characters. 
  IF (some expression) THEN 
     IF (some expression) THEN 
        IF (some expression) THEN 
           <statements> 
        ELSIF (some expression) THEN 
           <statements> 
        END IF; 
     END IF; 
  END IF; 
  <statements> 
 
 Statements following the WHEN clause of an exception handler should be indented five 
spaces, in order to create a column-like effect within the exception handler. 
Correct: 
  EXCEPTION 
     WHEN OTHERS THEN 
          DBMS_Output.Put_Line (SQLERRM); 
Incorrect: 
  EXCEPTION 
     WHEN OTHERS THEN 
        DBMS_Output.Put_Line (SQLERRM); 
 
 


---

## Page 7

SQL Joins 
 
SQL JOIN is one of the primary skills acquired by those who start working with relational databases. 
However, there’s much more than simple joins involved. There are many advanced concepts under 
the SQL JOINs umbrella, including different types of outer joins, self-joins, non-equi joins, and more. 
It’s important to know and use SQL JOINs best practices from the start: 
 
Define your SQL JOINs explicitly with JOIN and ON keywords. 
 
Make sure to select the correct SQL JOIN type. 
 
Carefully design the join condition. 
 
Use table aliases, especially with long table names. 
 
Use column aliases to make the query output more understandable. 
Use ANSI Joins Instead of Oracle Joins 
In Oracle SQL, there are two ways to join tables. You might be familiar with the ANSI method, which 
involves using JOIN keywords between tables: 
SELECT emp.* 
     , dept.* 
  FROM dept 
       INNER JOIN emp ON dept.dept_id = emp.dept_id; 
You can also do outer joins such as a LEFT JOIN: 
SELECT emp.* 
     , dept.* 


---

## Page 8

  FROM dept 
       LEFT JOIN emp ON dept.dept_id = emp.dept_id; 
There is another method which is occasionally referred to as an Oracle join, because the syntax is 
Oracle-specific. An inner join is done using the WHERE clause: 
SELECT emp.* 
     , dept.* 
  FROM emp, dept 
 WHERE dept.dept_id = emp.dept_id; 
An outer join is done by placing a (+) on the WHERE clause after the column that NULLs are allowed. 
For example, a LEFT JOIN can be written as: 
SELECT emp.* 
     , dept.* 
  FROM emp, dept 
 WHERE dept.dept_id = emp.dept_id(+); 
The recommendation with writing joins is to use the ANSI style (the JOIN and ON keywords) rather 
than the Oracle style (the WHERE clause with (+) symbols). 
 
Reason(s) 
 
In large queries, it’s easy to forget to add a WHERE clause to join a table, causing 
unnecessary cartesian joins and incorrect results. 
 
The WHERE clause should be used for filtering records, not for joining tables together. A 
subtle difference, but it makes the query easier to understand. 
 
ANSI joins are arguably easier to read, as you can see which section is used for joins and 
which is used for filtering data. 
 


---
