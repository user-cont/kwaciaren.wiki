# Mocking

### Flexmock

- Library for very easy mocking of Python objects.
- [ :computer: github.com/bkabrda/flexmock](https://github.com/bkabrda/flexmock), [ :scroll: documentation](https://flexmock.readthedocs.io/)
- ![PyPI - Python Version](https://img.shields.io/pypi/pyversions/flexmock.svg), [![PyPI](https://img.shields.io/pypi/v/flexmock.svg)](https://pypi.org/project/flexmock/), [:package: fedora packages](https://src.fedoraproject.org/rpms/python-flexmock)
- Allows specifying multiple attributes and methods together. Example of `git.Repo` mock:
```python
mocked_object = flexmock(
    active_branch="branch",
    working_dir="example/path",
    remote=lambda: flexmock(urls=["http://example/url"]),
)
```
- Easy checking of calls, replacing of the method implementation:
```python
mocked_object = (
    flexmock()
    .should_receive("get_project")
    .with_args(repo="repo", namespace="namespace")
    .replace_with(lambda repo, namespace: flexmock())
    .mock()
)
```
- Overwritting existing objects:
```python
MockedRepo = (
    flexmock(git.Repo)
    .should_receive("remote")
    .replace_with(lambda: flexmock(urls=["http://example/url"]))
    .mock()
)
repo = MockedRepo()
```
- Mocking of the imports (objects/functions used somewhere in the code) -- same syntax, but you do not need to finalize with `.mock()`:

```python
flexmock(
    git,
    Repo=flexmock(
        active_branch="branch", remote=lambda: flexmock(urls=["git/url"])
    ),
)
```

# TOX

- Test command line tool with support to check against multiple Python versions/interpreters.
- [ :computer: github.com/tox-dev/tox/](https://github.com/tox-dev/tox/), [ :scroll: documentation](https://tox.readthedocs.io/)
- ![PyPI - Python Version](https://img.shields.io/pypi/pyversions/tox.svg), [![PyPI](https://img.shields.io/pypi/v/tox.svg)](https://pypi.org/project/tox/), [:package: fedora packages](https://src.fedoraproject.org/rpms/python-tox)
