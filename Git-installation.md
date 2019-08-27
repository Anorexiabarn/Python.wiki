1. Först så laddade jag ner portableGit via en länk 
(https://github.com/git-for-windows/git/releases/download/v2.23.0.windows.1/PortableGit-2.23.0-64-bit.7z.exe)

2. Sedan så skapade vi en mapp i C; driven som heter "tools".

3. Sen så flyttade jag portableGit till "tools" mappen.

4. Sen så skapade jag en path till "C:\tools\portableGit\bin"

5. sedan skriv "Git" i Powershell i administratör läge 
-----------------------------------------------------------
6. cd \ i powershell
7. sedan skapar du en mapp som heter "code" mkdir code
8. Sen så skaru in i code mappen cd code
9. Där skapar du en mapp i code mkdir pyintro
10. Sen så går du in i pyintro mappen genom att skriva cd .\pyintro\
11. Sedan skriver man Git init
12. Sen så skapade vi en README fil genom att skriva echo "# python intro" >> README.md
13. för att se om det fungerade så skrev vi "ls" för att se filerna i direktorit vi är i.
14. efter det så skrev vi "git add ." och efter det skrev vi "git status"
15. Sen så skrev vi "git commit -m "Första Lektionen" "
16. sedan så skrev jag "git remote add origin https://github.com/Anorexiabarn/Python.git"
17. efter det så pushade vi filen "git push -u origin master" och loggade in via sin github account.