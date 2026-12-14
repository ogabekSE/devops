# GitHub'ga push (o'z kompyuteringizda)

1. Zip'ni oching va ichidagi fayllarni (README.md, .github, .tekton) repo papkangizga nusxalang
   (README.md ni mavjud README bilan birlashtiring yoki almashtiring).
2. Repo papkasida:

   git add README.md .github .tekton
   git commit -m "Add CI/CD workflow, Tekton tasks and pipeline"
   git push origin main

3. Tekshiring: GitHub -> Actions -> workflow yashil bo'lishi kerak.
4. URL'lar: https://github.com/<username>/<repo>/blob/main/README.md
            https://github.com/<username>/<repo>/blob/main/.github/workflows/workflow.yml
            https://github.com/<username>/<repo>/blob/main/.tekton/tasks.yml
