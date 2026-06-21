# mypackage

A simple Python package that returns the top **n** values from an array in descending order.

## Features

- Returns the top **n** values from a list or array.
- Sorts values in descending order.
- Easy to install and use.
- Includes unit tests.

## Installation

Install directly from GitHub:

```bash
pip install git+https://github.com/Ng-RobGithub/mypackage.git
```

To upgrade to the latest version:

```bash
pip install --upgrade git+https://github.com/Ng-RobGithub/mypackage.git
```

## Usage

Import the module:

```python
from mypackage import myModule
```

Call the `top_n()` function:

```python
myModule.top_n(
    [8, 3, 2, 7, 4],
    3
)
```

### Output

```python
[8, 7, 4]
```

## Running Tests

Run the tests from the project root:

```bash
pytest
```

## Project Structure

```text
mypackage/
│
├── mypackage/
│   ├── __init__.py
│   └── myModule.py
│
├── tests/
│   └── test.py
│
├── README.md
├── setup.py
└── .gitignore
```

## Author

**Ngozi Agomuonso**

GitHub: https://github.com/Ng-RobGithub
Email: [ngrob4real@gmail.com](mailto:ngrob4real@gmail.com)

## License

This project is licensed under the MIT License.
