# Vote

A web app for forming teams by vote. Users apply to a team, and its members vote on each applicant. Everyone has to agree before the applicant can join.

Built by a team of five in 10 days, Nov 2019.

## Tech

Servlet/JSP, MyBatis, Oracle 11g, jQuery

## My part

- Login and waiting status with filters and sessions
- Member controller
- DAO implementation
- Dynamic queries in MyBatis

## Notes

- We wrote our own front controller. It uses annotations and reflection to map requests, which removed a lot of repeated code.
