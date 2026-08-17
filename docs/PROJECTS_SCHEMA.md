# Project Data Schema

`js/projects-data.js` exports one array on
`window.PROJECTS`.

## Fields

| Field | Type | Required |
| --- | --- | --- |
| `name` | string | yes |
| `summary` | string | yes |
| `stack` | string[] | yes |
| `url` | string | no |
| `repo` | string | no |
| `year` | number | no |
| `tags` | string[] | no |

## Rules

- Verify every URL before you add it.
- Do not list a dead deployment.
- Use one tag vocabulary across entries.
