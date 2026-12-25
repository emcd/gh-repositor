.. vim: set fileencoding=utf-8:
.. -*- coding: utf-8 -*-
.. +--------------------------------------------------------------------------+
   |                                                                          |
   | Licensed under the Apache License, Version 2.0 (the "License");          |
   | you may not use this file except in compliance with the License.         |
   | You may obtain a copy of the License at                                  |
   |                                                                          |
   |     http://www.apache.org/licenses/LICENSE-2.0                           |
   |                                                                          |
   | Unless required by applicable law or agreed to in writing, software      |
   | distributed under the License is distributed on an "AS IS" BASIS,        |
   | WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. |
   | See the License for the specific language governing permissions and      |
   | limitations under the License.                                           |
   |                                                                          |
   +--------------------------------------------------------------------------+

*******************************************************************************
                                  gh-repositor
*******************************************************************************

.. image:: https://github.com/emcd/gh-repositor/actions/workflows/tester.yaml/badge.svg?branch=master&event=push
   :alt: Tests Status
   :target: https://github.com/emcd/gh-repositor/actions/workflows/tester.yaml

.. image:: https://emcd.github.io/gh-repositor/coverage.svg
   :alt: Code Coverage Percentage
   :target: https://github.com/emcd/gh-repositor/actions/workflows/tester.yaml

.. image:: https://img.shields.io/github/license/emcd/gh-repositor
   :alt: Project License
   :target: https://github.com/emcd/gh-repositor/blob/master/LICENSE.txt


🗄️ **Create and configure GitHub repositories from the command line** —
``ghrepositor`` creates a new public GitHub repository and applies your
standard secrets, branch protections, and Pages deployment policies in one run.


The tool is for maintainers who create repositories repeatedly and want every
new project to start from the same baseline: signed-commit protection on
``master`` and ``release-*`` branches, deployment policies for the ``master``
branch and ``v[0-9]*`` release tags, and GitHub Pages served through GitHub
Actions. A small Python library surface underlies the command, but the
executable is the primary interface.


Key Features ⭐
===============================================================================

* **One-command repository creation** — creates the GitHub repository and
  reports its URL when configuration completes.

* **Standard secrets installed** — adds your commit-signing and Anthropic API
  keys as encrypted repository secrets.

* **Signed-commit branch protection** — protects ``master`` and ``release-*``
  branches so commits must be signed.

* **Pages and deployment policies** — configures GitHub Pages through GitHub
  Actions, with deployment branch policies for ``master`` and ``v[0-9]*`` tags.

* **Flexible credentials** — reads the GitHub token, signing key, and API key
  from environment variables, the ``gh`` CLI, your GPG keyring, or a ``.env``
  file.




Installation 📦
===============================================================================

``gh-repositor`` is not yet published to PyPI, so the registry install commands
below will not work until publication is enabled. Until then, install directly
from GitHub with ``uv``:


::

    uv tool install git+https://github.com/emcd/gh-repositor

Method: Install Executable Script
-------------------------------------------------------------------------------

Install via the `uv <https://github.com/astral-sh/uv/blob/main/README.md>`_
``tool`` command:

::

    uv tool install gh-repositor

or, run directly with `uvx
<https://github.com/astral-sh/uv/blob/main/README.md>`_:

::

    uvx --from gh-repositor ghrepositor

Or, install via `pipx <https://pipx.pypa.io/stable/how-to/install-pipx.html>`_:

::

    pipx install gh-repositor

Method: Install Python Package
-------------------------------------------------------------------------------

Install via `uv <https://github.com/astral-sh/uv/blob/main/README.md>`_ ``pip``
command:

::

    uv pip install gh-repositor

Or, install via ``pip``:

::

    pip install gh-repositor


Usage 💡
===============================================================================

Try the command without installing anything by running it ephemerally straight
from GitHub:


::

    uvx --from git+https://github.com/emcd/gh-repositor ghrepositor --help

Create and configure a new repository by supplying your credentials and passing
the new repository name as the single positional argument. The GitHub token,
commit-signing key, and Anthropic API key can come from environment variables,
from ``gh`` and your GPG keyring, or from a ``.env`` file in the working
directory:


::

    export GITHUB_TOKEN='<your GitHub token>'
    export GPG_SIGNING_KEY='<your exported signing subkey>'
    export ANTHROPIC_API_KEY='<your Anthropic API key>'
    ghrepositor my-new-project

The command creates the public repository, installs the two secrets, applies
signed-commit protection to ``master`` and ``release-*``, configures GitHub
Pages through GitHub Actions, and prints the new repository URL. The name must
not already exist under your account, and the run fails before creating
anything if any required credential is missing.


Documentation 📚
===============================================================================

* Full project documentation: https://emcd.github.io/gh-repositor/stable/sphinx-html/
* API reference: https://emcd.github.io/gh-repositor/stable/sphinx-html/api.html
* Release notes: https://github.com/emcd/gh-repositor/blob/master/documentation/changelog.rst (no releases published yet)



Contribution 🤝
===============================================================================

Contribution to this project is welcome! However, it must follow the `code of
conduct
<https://emcd.github.io/documentation-common/v1/sphinx-html/common/conduct.html>`_
for the project.

Please file bug reports and feature requests in the `issue tracker
<https://github.com/emcd/gh-repositor/issues>`_ or submit `pull
requests <https://github.com/emcd/gh-repositor/pulls>`_ to
improve the source code or documentation.

For development guidance and standards, please see the `development guide
<https://emcd.github.io/gh-repositor/stable/sphinx-html/contribution.html#development>`_.


Additional Indicia
===============================================================================

.. image:: https://img.shields.io/github/last-commit/emcd/gh-repositor
   :alt: GitHub last commit
   :target: https://github.com/emcd/gh-repositor

.. image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-inverted-border-orange.json
   :alt: Copier
   :target: https://github.com/copier-org/copier

.. image:: https://img.shields.io/badge/%F0%9F%A5%9A-Hatch-4051b5.svg
   :alt: Hatch
   :target: https://github.com/pypa/hatch

.. image:: https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit
   :alt: pre-commit
   :target: https://github.com/pre-commit/pre-commit

.. image:: https://microsoft.github.io/pyright/img/pyright_badge.svg
   :alt: Pyright
   :target: https://microsoft.github.io/pyright

.. image:: https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json
   :alt: Ruff
   :target: https://github.com/astral-sh/ruff


Other Projects by This Author 🌟
===============================================================================


* `agentmux <https://github.com/emcd/agentmux>`_  (`agentmux <https://crates.io/crates/agentmux/>`_ on Crates.io)

  📡 Provides **relays for inter-agent communication** and a single pane of glass for managing multiple agent harness sessions.
* `cistella <https://github.com/emcd/cistella>`_  (`cistella <https://crates.io/crates/cistella/>`_ on Crates.io)

  🧱 A **sandboxing application** which **isolates agent sessions** via various technologies.
* `nb-mcp-server <https://github.com/emcd/nb-mcp-server>`_  (`nb-mcp-server <https://crates.io/crates/nb-mcp-server/>`_ on Crates.io)

  🗒️ An MCP server wrapping the ``nb`` CLI for **LLM-friendly note-taking**.
* `python-accretive <https://github.com/emcd/python-accretive>`_ (`accretive <https://pypi.org/project/accretive/>`_ on PyPI) 

  🌌 A Python library package which provides **accretive data structures** - collections which can grow but never shrink.
* `python-classcore <https://github.com/emcd/python-classcore>`_ (`classcore <https://pypi.org/project/classcore/>`_ on PyPI)

  🏭 A Python library package which provides **foundational class factories and decorators** for providing classes with attributes immutability and concealment and other custom behaviors.
* `python-detextive <https://github.com/emcd/python-detextive>`_ (`detextive <https://pypi.org/project/detextive/>`_ on PyPI)

  🕵️ A Python library which provides consolidated text detection capabilities for reliable content analysis. Offers MIME type detection, character set detection, and line separator processing.
* `python-dynadoc <https://github.com/emcd/python-dynadoc>`_ (`dynadoc <https://pypi.org/project/dynadoc/>`_ on PyPI)

  📝 A Python library package which bridges the gap between **rich annotations** and **automatic documentation generation** with configurable renderers and support for reusable fragments.
* `python-falsifier <https://github.com/emcd/python-falsifier>`_ (`falsifier <https://pypi.org/project/falsifier/>`_ on PyPI)

  🎭 A very simple Python library package which provides a **base class for falsey objects** - objects that evaluate to ``False`` in boolean contexts.
* `python-frigid <https://github.com/emcd/python-frigid>`_ (`frigid <https://pypi.org/project/frigid/>`_ on PyPI)

  🔒 A Python library package which provides **immutable data structures** - collections which cannot be modified after creation.
* `python-ictr <https://github.com/emcd/python-ictr>`_ (`ictr <https://pypi.org/project/ictr/>`_ on PyPI) 

  🍦 **Non-Intrusive Debugging** - A Python library which provides flavored traces, configuration hierarchies, customized outputs, and ready-made recipes for logging and debug printing.
