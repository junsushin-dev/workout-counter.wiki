## Workout
| function                         | method | path          | query string | request body | response body | Other     |
|----------------------------------|--------|---------------|--------------|--------------|---------------|-----------|
| Create new daily workout         | POST   | /api/workouts |              | (1)          | (3)           | exercise with the given name must exist, used for adding newly added exercises not yet added to the weekly routine
| Read daily workouts              | GET    | /api/workouts | (2)          |              | (3)           | server will create new workouts based on weekly routines if workouts are not yet created for the day
| Update daily workout done counts | PATCH  | /api/workouts |              |              |               |

<details>
<summary> (1) - POST request body </strong> </summary>

```javascript
{
  "name": "Push-ups"
}
```
</details>

<details>
<summary> (2) - GET query string </strong> </summary>

```javascript
{
  "date": "2021-01-07" // (YYYY-MM-DD)
}
```
</details>

<details>
<summary> (3) - POST & GET response body </strong> </summary>

```json
{
    "workouts": [
        {
            "id": 5,
            "exercise": {
                "id": 1,
                "name": "Push-ups",
                "count": 100
            },
            "done": 10,
            "date": "2021-01-12"
        },
        {
            "id": 6,
            "exercise": {
                "id": 2,
                "name": "Pull-ups",
                "count": 50
            },
            "done": 0,
            "date": "2021-01-12"
        }
    ]
}
```
</details>

<details>
<summary> (4) - PATCH request body </strong> </summary>

```json
{
  "date": "2021-01-12",
  "name": "Push-ups",
  "done": 20
}
```
</details>