# Kartoza Handbook

Organisational Handbook and Technical Docs Repository for Kartoza. Here is where we highlight the procedures, principles and processes related to Development, DevOps and GIS, in line with the organisation's best practices. Please review this content at [https://kartoza.github.io/TheKartozaHandbook](https://kartoza.github.io/TheKartozaHandbook) for more information.

# GitHub Learning Summary

## My Experience Exploring GitHub
Exploring GitHub has been insightful. It helped me understand how developers collaborate on projects using version control. I practiced using repositories, exploring other users’ work, and making my own contributions.

## What I Learned: Forks, Branches, and Pull Requests
- **Forks**: A fork is a personal copy of someone else’s repository. I used this to work on a project independently without affecting the original.
- **Branches**: Branches allow me to work on new features or fixes without touching the main project. This supports safer development and testing.
- **Pull Requests (PRs)**: PRs are used to propose changes from my fork or branch to the original repository. This is the formal way to contribute to someone else's project.

## Markdown Syntax and Uses
Markdown is a lightweight markup language used to format text. It’s widely used in GitHub for README files and documentation.

Some common syntax includes:
- `#` for headings
- `**bold**` and `*italic*`
- `-` or `*` for bullet lists
- `` `code` `` for inline code and triple backticks for code blocks

Markdown helps keep documentation clean, readable, and consistent across projects.


## Building the Kartoza Handbook as a PDF

### Check out the code

You need both the Kartoza Handbook repo and the mkdocs pdf building repo:

```bash
git clone git@github.com:kartoza/TheKartozaHandbook.git
```

### Install Dependencies (non direnv and venv way)

You need to install these packages:

```bash
pip install mkdocs-with-pdf
pip install mkdocs-material
pip install mdx_gh_links
pip install mkdocs-pdf-export-plugin
```

### Install Dependencies (venv way)

Initial setup

```bash
virtualenv --python=python3 env
source env/bin/activate
pip install -r requirements.txt
```

Subsequent sessions:

```bash
source env/bin/activate
```
When you are done with your session, deactivate your venv:

```bash
deactivate
```

### Using direnv (more preferred way)

Initial setup done once:

1. Install direnv with your package manager
2. Make sure it is set up in your bashrc 
```
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
source ~/.bashrc
```
3. Enter this git directory in your shell
4. ```pip install -r requirements.txt```

After this, whenever you enter the directory, direnv will load your direnv and penv for you. See .envrc for details on how it is configured.


### Build the documentation

> Note that whenever you add new sections to nav in the mkdocs.yml
> (used for building the web version), you should apply those same
> edits to mkdocs-pdf.yml if you want those new sections to appear
> in the pdf too.

```bash
cd  docs
./build-docs-pdf.sh
xdg-open TheKartozaHandbook.pdf
```

If you are in VSCode, you can also just run the 'Compile PDF' task. The
generated PDF will be placed in docs/pdfs/.
