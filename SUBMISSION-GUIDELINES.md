# DSA Weekly Submission Guidelines

This repository is the official ACM-W DSA roadmap and resource hub. Members should **not** push their solutions directly to this repository.

## 1. Set up your own copy

1. Open the [ACM-W DSA repository](https://github.com/anya-root132/ACM_W_DSA).
2. Click **Fork** to create a copy under your own GitHub account.
3. Clone your fork to your computer:

   ```bash
   git clone https://github.com/YOUR-USERNAME/ACM_W_DSA.git
   cd ACM_W_DSA
   ```

4. Keep the original repository as the source of weekly topics and resources. If the roadmap is updated, use **Sync fork** on GitHub to bring those changes into your fork.

## 2. Organise your solutions

Inside your fork, create a folder for each week. Use this naming convention:

```text
ACM_W_DSA/
├── Week-01/
│   ├── problem-01-two-sum/
│   │   ├── solution.py
│   │   └── README.md
│   └── problem-02-valid-anagram/
│       ├── solution.py
│       └── README.md
├── Week-02/
│   └── ...
└── README.md
```

Use the language you are learning or are most comfortable with. Name files clearly, for example `two_sum.py`, `two_sum.cpp`, or `two_sum.java`.

## 3. What to include for each problem

- Your source code, with a meaningful filename.
- A short `README.md` or explanation in your weekly reflection containing the problem link and your approach.
- Time and space complexity, where you can identify them.
- Any important edge cases you considered.

You do not need to create a separate explanation file for every small exercise. For a problem you found challenging, use `templates/PROBLEM-SOLVING-TEMPLATE.md` to explain your reasoning.

## 4. Commit and push your work

From your local repository:

```bash
git add .
git commit -m "Add Week 01 DSA practice"
git push origin main
```

If your fork uses a different default branch, replace `main` with that branch name. You can also upload files through the GitHub website if you are not comfortable with Git yet.

## 5. Submit your weekly check-in

At the end of each week:

1. Push the solutions you completed to your fork.
2. Copy your GitHub fork URL.
3. Complete the ACM-W weekly Google Form.
4. Paste your fork URL and list the problems attempted and solved.

A GitHub link alone does not count as the weekly check-in. The form is how we record participation consistently.

## 6. How progress is reviewed

- Peer coordinators check whether group members submitted the form and whether the linked repository is accessible.
- i will spot-check a small sample of solutions for correctness and explanation.
- You are not expected to solve every stretch problem. Solve the ones u find interesting. Focus on understanding and consistent progress.
- If you are stuck mention the problem and what you tried in the form so the team can identify topics for a doubt clearing sessions which i plan to conduct every other week.

## 7. Weekly reflection

Use `templates/WEEKLY-REFLECTION.md` to think about what you learned, what was difficult, and what support you need. It is a self-assessment tool, not a test. You may keep one reflection per week in your fork, for example `Week-01/reflection.md`.

## 8. Be considerate

- Do not copy another member's solution and submit it as your own.
- Discuss approaches and help one another, but write and understand your own code.
- Do not include passwords, API keys, private information, or unrelated personal files in your repository.
- Ask your peer coordinator or DSA Head if you have trouble accessing GitHub or submitting your work.

**Remember:** progress matters more than speed. A well-understood solution is better than several copied solutions.
