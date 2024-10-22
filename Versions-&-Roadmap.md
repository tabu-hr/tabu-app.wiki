The system is versioned by using Semantic Versioning (https://semver.org/).

The specification details what each major and minor application version should contain. Each version has a specific goal, and the following versions build atop it.

The initial major version, counted as zero (0), will have an evolving API and previous minor versions within it won’t be backward compatible, which is in contrast to the usual Semantic Versioning.

Patches for a minor version can be made to fix bugs, but not add new features.

# Initial versions
## 0.1: Logging in
The application’s home screen contains:
- Tabu logo with the link to https://tabu.hr/,
- options for logging into the system (as specified below).

The user is able to log into the application using their Google account, if that email exists in the Tabu database.
- Google’s login service is used for logging in.
- Only the email is required from the Google account.
- The email is checked against the `user` table.

After logging in to the application, the user is taken to the application’s main screen.
- The screen contains the Tabu logo with the link to https://tabu.hr/.
- The screen contains additional features, as written below.

The user can view their own salary on the application’s main screen.
- The user’s current net salary is displayed, from the `salary` table.
- This is used just to verify the system works, and other information will be added in later versions.

## 0.2: Main filters
The user can filter the comparable data on the application’s main screen.
- The main filters are displayed. They filter the data for comparable users based on their: `position`, `seniority`, `tech`, `country_salary`, `contract_type`.
- All data is retrieved from the latest entry in the `submission` table for the user.
- Each filter option is displayed only if there are at least 5 comparable users with that filter value.

Filter options:
- The option to filter by `position` is limited by `position_group`. The user is not allowed to change the `position_group` within the application.
- The option to filter by `position` is limited to two options: the user’s current position and the option _Other positions_. The option _Other positions_ retrieves the data for all users in the same `position_group`, but not the same `position`. The user can select both options.
- The option to filter by `seniority` is limited to Junior, Middle, and Senior. The user can select multiple options.
- The option to filter by `tech` is limited to all available technologies based on other filters. The technologies are sorted alphabetically. The user can select multiple options.
- The option to filter by `country_salary` lists all available countries, based on other filters. The countries are sorted alphabetically. The user can select multiple options.
- The option to filter by `contract_type` lists all available contract types, based on other filters. The contract types are sorted descending by the number of salaries for that contract type. The user can select multiple options.

Default values:
- The default value for the filter _Position_ is the same `position` as the user.
- The default value for the filter _Seniority_ is the same `seniority` as the user.
- The _Technology_ filter is blank by default. This state must allow all technologies to be accepted, including no technology.
- The default value for the filter _Salary country_ is the same `country_salary` as the user.
- The default value for the filter _Contract type_ is the same `contract_type` as the user.

The user can compare themselves to the comparable market on the application’s main screen.
- The average and median salaries of the users as set by the filters are displayed.
- The number of comparable users is displayed.
- The difference between the user’s salary and the comparable average and median salaries is displayed.
- If the difference stated above is equal to or greater than zero (0), the difference is written in green.
- If the difference stated above is less than zero (0), the difference is written in red.

# To be included in later versions
- The page displays the percentage of salaries higher than theirs, in the comparable market.
- The page displays the percentage of salaries lower than theirs, in the comparable market.
- Comparison with the whole market
- OpenAI advice
- Net/gross checkbox
- Inflation
- My profile
- Additional position
- Benefits - split into multiple versions?
- Login with a non-Google account, create password, reset password.
- Footer links: Tabu for businesses, Methodology, Feedback, Discord Community invite
- Dark Mode
- Usage metrics? It may already be covered by Google Analytics
- History data - can use the same tables (user, salary, company), in addition to the `history` table - the other tables currently only have the latest data per user.

# Ideas for future versions
- Pension calculator - How much will your pension be?
- Job search based on position, seniority and salary?
- Choose how often you are reminded to update your data in Tabu, and through which channels. Saved query in BigQuery "2024-07-23 ponašanje korisnika ažuriranje"