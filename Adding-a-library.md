## uv

### Install Repo as Library

```
uv add "template @ git+https://github.com/EricApgar/template.git>" --tag <release tag>
```
or
```
uv add git+https://github.com/EricApgar/template.git>@<release tag>
```
or
```
uv add git+https://github.com/EricApgar/template.git> --tag <release tag>
```

### Install Repo as Library with Optional Dependency
```
uv add "template[option_1] @ git+https://github.com/EricApgar/template.git>" --tag <release tag>
```

### Install Repo as Library with Multiple Optional Dependencies
```
uv add "template[option_1, option_2] @ git+https://github.com/EricApgar/template.git>" --tag <release tag>
```

## pip

### Install Repo as Library

```
pip install "template @ git+https://github.com/EricApgar/template.git>@<release tag>"
```
or
```
pip install git+https://github.com/EricApgar/template.git>@<release tag>
```

### Install Repo as Library with Optional Dependency
```
pip install "template[option_1] @ git+https://github.com/EricApgar/template.git>@<release tag>"
```

### Install Repo as Library with Multiple Optional Dependencies
```
pip install "template[option_1, option_2] @ git+https://github.com/EricApgar/template.git>@<release tag>"
```






```
pip install git+<full path to GitHub Repo>@<release tag>
```