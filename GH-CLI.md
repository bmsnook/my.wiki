## Installing gh (MacOS)
```
brew install gh
```

## Setting up gh
```
gh auth login
```

## Creating a Repo from Local dir
```
cd ${GIT_SCRATCH_DIR}/BLAH
gh repo create BLAH --private --source . --remote upstream --push
```
