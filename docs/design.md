# Course Planner MCP Server Design

## Pitch

I am building a Course Planner MCP Server for university students.
The goal is to help students organize their courses, assignments, exams, and deadlines.
The MCP server exposes tools that allow AI assistants to manage academic information.

## User & Demo Story

A university student asks the AI assistant:
"Show me my upcoming assignments and exams."

The AI uses the Course Planner MCP tools to retrieve the student's academic tasks.
The tools return structured information, and the assistant provides an organized summary.

## Tool Inventory

| tool_name | description | inputs | output | priority |
|---|---|---|---|---|
| add_course | Add a new course | course name, code | course object | P0 |
| list_courses | Retrieve all courses | none | courses list | P0 |
| add_assignment | Add an assignment or deadline | title, course, date | assignment object | P0 |
| get_schedule | Get upcoming academic events | date range | events list | P1 |
| update_task | Update assignment information | task id, changes | updated task | P1 |

## Out of Scope

- User authentication
- Mobile application
- Paid external APIs

## Success Criteria

- [ ] User can add and retrieve courses.
- [ ] User can add assignments with deadlines.
- [ ] MCP Inspector displays all tools correctly.

## Risks

1. Data storage complexity.
   Mitigation: Use simple local JSON storage.

2. Tool design changes.
   Mitigation: Review design with mentor before implementation.