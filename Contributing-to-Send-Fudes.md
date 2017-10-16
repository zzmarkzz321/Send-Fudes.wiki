## Git Flow:

For this project we have 4 main branches:
1. Master (main)
2. Development
3. Hotfix1
4. Hotfix2

All new contributions should branch from master and push into Development. 

Example git-flow:
1. Create a branch from master
```bash
git checkout -b feature/<your-feature>
```
2. Make you changes
3. Add all you required changes to the stream
```bash
Add specific file changes
git add <file-name> <file-name-2> <file-name-3>

or
// Add all your new changes
git add .
```
4. Commit your changes
```bash
git commit -m "description of changes"
```
5. push your changes remotely
// first time
git push --set-upstream origin <your-branch-name>

or

// after the first
git push
```

## Making a PR

Please make a PR to merge into Development as a base. 