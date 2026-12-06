# Contributing to LibreFind

First off, thank you for considering contributing to LibreFind! It's people like you who make
LibreFind a great tool to discover and replace proprietary apps with FOSS alternatives.

This guide covers the main ways to help, what makes a good submission, and the ground rules for
code contributions. The canonical web version is available at
[librefind.net/contributing](https://librefind.net/contributing/).

> [!TIP]
> If possible, we kindly encourage opening issues and pull requests on our
> [Codeberg repository](https://codeberg.org/librefind/librefind). The
> [GitHub repository](https://github.com/librefind/librefind) is a mirror.

## Ways to Contribute

- **Submit FOSS alternatives** and proprietary targets to the database.
- **Review and vote** on pending submissions in the Community queue.
- **Translate** LibreFind on [Weblate](https://hosted.weblate.org/engage/librefind/).
- **Report bugs** and suggest features.
- **Contribute code** via pull requests.
- **Report security issues** privately (see [SECURITY.md](SECURITY.md)).

You do not need to be a developer to help. Curating accurate app data and reviewing submissions
are some of the most valuable contributions.

---

## 1. Submit New Alternatives

The core of LibreFind is its crowdsourced database of FOSS alternatives. You can submit apps from
inside the Android app, or from the web:

- [Submit an app](https://librefind.net/submit)
- [Review the community queue](https://librefind.net/community)

### Before You Submit

- **Search first.** Check whether the FOSS app or proprietary target already exists. Duplicate
  submissions slow down review.
- **Use official sources.** Prefer the app's website, repository, F-Droid listing, and license file
  over third-party app stores or blog posts.
- **Submit one app per entry.** Do not bundle unrelated apps into a single submission.
- **Write for humans.** Descriptions should explain what the app does and why it is a good
  alternative, not just repeat the tagline.

### Submission Fields

| Field                       | Required                     | Guidance                                                                                                                                                                                                                                                                  |
|-----------------------------|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **App Name**                | Yes                          | The official name of the FOSS application (e.g. *NewPipe*).                                                                                                                                                                                                               |
| **Package Name**            | Yes                          | The unique Android package ID in reverse-DNS form (e.g. `org.schabi.newpipe`). This is used to match installed apps, so it must be exact.                                                                                                                                 |
| **Description**             | Yes (FOSS)                   | A brief explanation of what the app does, its key features, and why it is a good alternative. Optional for proprietary targets.                                                                                                                                           |
| **Category**                | Yes                          | Choose the closest category from the list. Pick the primary use case, not every category that might apply.                                                                                                                                                                |
| **Target Proprietary Apps** | Yes (for a FOSS alternative) | Select the proprietary apps this FOSS app replaces. For example, select *YouTube* when submitting *NewPipe*. If the proprietary app is missing, submit it as a new proprietary target first.                                                                              |
| **Repository URL**          | Yes (FOSS)                   | Link to the source code (e.g. `https://github.com/TeamNewPipe/NewPipe`). It must be an `https://` URL on a recognized forge such as GitHub, GitLab, Codeberg, SourceHut, or a self-hosted Gitea/Forgejo instance. This is how we verify the app is genuinely open source. |
| **F-Droid ID**              | No                           | The package ID used on F-Droid, if the app is listed there. It is often the same as the **Package Name**, but not always.                                                                                                                                                 |
| **License**                 | Yes (FOSS)                   | Select the license from the list (e.g. GPL-3.0, MIT, Apache-2.0). If the project uses a custom or uncommon license, choose **Other** and specify it.                                                                                                                      |

### Review Process

- New submissions enter the **Community queue** as pending.
- Community members can vote, comment, and suggest edits. A submission is auto-approved once it
  reaches a net score of **+5**.
- Maintainers may reject a submission with a reason, such as duplicate, wrong category, fake
  submission, or not enough information.
- You can edit your own pending or rejected submissions. Any signed-in user can also suggest
  improvements to pending entries.
- Approved submissions earn reputation points and can unlock community badges.

Please verify your data before submitting. Accurate entries are approved faster and keep the
database useful for everyone.

---

## 2. Improve Translations

Help make LibreFind accessible to more users by translating it into your language.

- We use **[Weblate](https://hosted.weblate.org/engage/librefind/)** exclusively.
- Choose your language on Weblate and start translating. No coding experience is required.
- Please do **not** submit translations through Crowdin or edit translated strings directly in a
  pull request; Weblate is the source of truth, and other changes may be overwritten.

---

## 3. Report Bugs and Request Features

Open an issue on [Codeberg](https://codeberg.org/librefind/librefind/issues) (preferred) or
[GitHub](https://github.com/librefind/librefind/issues).

Before opening an issue:

- **Search existing issues** to avoid duplicates.
- **Use a clear, descriptive title.**
- **For bugs**, include:
    - LibreFind version and where you installed it from (F-Droid, IzzyOnDroid, GitHub, etc.)
    - Android version and device model
    - Exact steps to reproduce the problem
    - What you expected to happen and what actually happened
    - Screenshots, screen recordings, or logs if relevant
- **For features**, explain the problem you want to solve and why it fits LibreFind's scope.

> [!WARNING]
> Do **not** report security vulnerabilities in public issues, discussions, or pull requests.
> Follow the private disclosure process in [SECURITY.md](SECURITY.md) instead.

---

## 4. Code Contributions

Developers are welcome to contribute code. LibreFind is an Android app built with Kotlin, Jetpack
Compose, MVVM, Koin, Room, and Supabase.

### Workflow

1. **Fork** the repository.
2. **Clone** your fork.
3. Create a **branch** for your change, using a descriptive name such as `feature/add-search-bar`
   or `fix/note-saving`.
4. Make your changes, following the existing structure, naming, and style.
5. **Commit** with clear, descriptive messages.
6. Push to your fork and open a **Pull Request**.
7. Respond to review feedback. All pull requests must be reviewed by a maintainer before merging.

Do not push directly to `main`.

### Pull Request Guidelines

- Keep each PR focused on one change. Split unrelated fixes into separate PRs.
- Explain **what** changed and **why**, and link the related issue if there is one.
- Include screenshots or a short recording for UI changes.
- Mention any new dependencies and why they are needed.
- Update documentation or comments when behavior changes.
- Make sure the project still builds and the affected flows work.

### AI Usage Guidelines

We welcome contributions made with the help of AI, but we have strict guidelines to ensure code
quality and maintainability:

1. **Mandatory hand-review**: Do not blindly copy-paste AI-generated code. You are strictly
   responsible for every line of code in your pull request. Read, understand, and manually review
   all AI-generated code before submitting.
2. **Architectural adherence**: AI tools often suggest generic solutions. Ensure any generated code
   fits LibreFind's architecture (Jetpack Compose, MVVM, Koin DI, Supabase, and Room). Correct it
   before submitting if it does not.
3. **Responsibility**: You are fully responsible for the functionality, security, and performance
   of your contribution, regardless of whether AI assisted in writing it.

### Ground Rules

- **Privacy first**: User data is stored locally. Never introduce analytics, tracking, or network
  calls that leak user data.
- **Testing**: Ensure your changes do not break existing functionality. Test manually, and avoid
  running automated test commands like `./gradlew test` unless absolutely necessary in your local
  environment; the maintainer prefers manual testing.
- **Commit messages**: Write clear and descriptive commit messages.
- **Respect the existing design**: Match the project's patterns rather than introducing a parallel
  way of doing things.

---

## 5. Community

Be welcoming, inclusive, and respectful to all community members. We want to foster a positive
environment where everyone feels comfortable contributing.

- [Matrix Room](https://matrix.to/#/#librefind:matrix.org)
- [Telegram Group](https://t.me/librefind)
- [Reddit](https://www.reddit.com/r/LibreFind)

For general questions, contact **support@librefind.net**.

Every contribution counts, whether it is a single app submission, a translation, a bug report, or
a line of code. Thank you for helping make LibreFind better!
