## Workout
| function                         | method | path          | query string | request body | response body |
|----------------------------------|--------|---------------|--------------|--------------|---------------|
| Create new daily workouts        | POST   | /api/workouts |              | (1)          | (3)           |
| Read daily workouts              | GET    | /api/workouts | (2)          |              | (3)           |
| Update daily workout done counts | PATCH  | /api/workouts |              |              |               |

<details>
<summary> (1) - POST request body </strong> </summary>

```javascript
{
  "day": 0 // (sunday - 0 ~ saturday - 6)
}
```
</details>

<details>
<summary> (2) - GET query string </strong> </summary>

```json
{
  "date": "Fri Jan 01 2021 17:21:18 GMT+0900 (대한민국 표준시)"
}
```
</details>

<details>
<summary> (3) - POST & GET response body </strong> </summary>

```json
{
  "workouts": [
    {
      "name": "Push-ups",
      "target": 100,
      "done": 0,
    },
    {
      "name": "Pull-ups",
      "target": 100,
      "done": 15,
    },
  ]
}
```
</details>

<details>
<summary> (4) - PATCH request body </strong> </summary>

```json
{
  "name": "Push-ups",
  "done": 20,
}
```
</details>