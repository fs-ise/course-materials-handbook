# Course Materials Handbook

The **FS-ISE Course Materials Handbook** brings together practical guidance for planning, organizing, delivering, and improving courses. The repository is being organized to include a reusable [Copier](https://copier.readthedocs.io/) template for creating course-specific repositories with a consistent starting structure and quality checks.

This repository is the FS-ISE successor to the earlier published handbook linked at the end of this page.

Canonical repository: <https://github.com/fs-ise/course-materials-handbook>

## Getting started

### Use the handbook

The handbook guides are being organized around three areas:

- `docs/course-structure.md` — organize a course and its materials.
- `docs/teaching-materials.md` — create and maintain teaching materials.
- `docs/quality-assurance.md` — check repository structure and content.

The existing working collection in [`teaching-finalize-prioritize/`](teaching-finalize-prioritize/) includes notes and resources on Quarto and course setup, student engagement, evaluation, and thesis supervision. These materials are the source for the curated guides as they are organized.

### Create a course repository

Once a tagged release of the template is available, install Copier and generate a course repository:

```bash
pipx install copier
copier copy --vcs-ref TAG gh:fs-ise/course-materials-handbook my-course
```

Replace `TAG` with the template release you want to use and `my-course` with the destination directory. The planned template is configured by `copier.yml` and its starter files live in `template/`. It is intended to provide a Quarto configuration, a course README starter, and a feedback file.

Keep the generated `.copier-answers.yml` with the course project. To bring a course repository forward to a newer template version, run `copier update` from that project, review the changes, and resolve any conflicts before merging.

## Repository structure

The target layout separates the handbook, course template, and validation tools:

| Path | Purpose |
| --- | --- |
| `docs/` | Guides for course structure, teaching materials, and quality assurance. |
| `copier.yml` | Copier questions and template configuration. |
| `template/` | Starter files copied into a new course repository. |
| `checks/` | Structure and content validation. |
| `tests/` | Tests for the validation checks. |
| `teaching-finalize-prioritize/` | Existing teaching notes and reference materials informing the handbook. |

## Development checks

The planned validation package and test suite will be run from the repository root:

```bash
python -m checks
python -m pytest
```

The checks are intended to cover the expected course-repository structure and content. The workflow at `template/.github/workflows/validate.yml` will apply validation to projects generated from the template.

## Contributing

Improvements to the handbook, template, or checks are welcome through issues and pull requests in the [FS-ISE repository](https://github.com/fs-ise/course-materials-handbook). When changing the template, update its documentation and tests as needed. Template changes should be tried on a generated course project before release; use versioned releases when creating projects so their starting point is reproducible.

## Related work

- [au-mbg.github.io/course-materials-handbook](https://au-mbg.github.io/course-materials-handbook/)
