# Definition of done
This is a list of criteria every issue must meet before it can be considered finished and closed.\
If any of the criteria are not met, its corresponding pull request cannot be approved and merged.\
The reviewer must describe what has to be improved in case of a failed review.

- Issue objectives described in the Issue must be met
- All functionality needs to have End-to-End (e2e) tests
- All internal logic needs to have unit/integration tests
- All Database models need to have an Entity-relationship diagram
- All API endpoints need to have Swagger UI decorators (documentation) [_link to how to use Swagger UI_](https://www.youtube.com/watch?v=dQw4w9WgXcQ)
- All of the Pull Request checks (Tests, Formatting, Linting etc) have to pass
- Has to be approved by at least one team member _(package-lock.json does not have to be reviewed)_
- The code does not have any bugs, performance issues or bad practises that the reviewer can spot
- Frontend content has to have mobile-friendly styling

In case of failing one of the requirements, the Pull Request will not be merged.\
The reviewer should comment on any changes they require directly in the Pull request (not in private chat).\
Whenever possible, the reviewer should mark the exact code that requires changing by using the [suggestion block](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/commenting-on-a-pull-request)