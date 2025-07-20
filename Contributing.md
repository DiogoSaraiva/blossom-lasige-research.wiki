## First Steps – Configure Development Environment

If you are a student, you may apply for a free JetBrains Student Pack.  
Just go to [their page](https://www.jetbrains.com/academy/student-pack/) and redeem it.

Install  Ubuntu (tested on Ubuntu 24.04)  if you haven't done so, and, if you haven’t done so already, [configure your SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

Then, with PyCharm already installed and running, click on **"Clone Repository"**, enter:
```
https://github.com/DiogoSaraiva/blossom-lasige-research.git
```

or in terminal run:

```bash
git clone --recurse-submodules https://github.com/DiogoSaraiva/blossom-lasige-research
```



----------

## SSH Authentication

In order to push, you need to use SSH authentication.  
To change from HTTPS to SSH, run the following:

```bash
cd blossom-lasige-research
git remote set-url origin git@github.com:DiogoSaraiva/blossom-lasige-research.git

cd blossom-lasige-research/blossom_public
git remote set-url origin git@github.com:DiogoSaraiva/blossom-public.git
```
##  License

This project inherits the license from the original project [blossom-public](https://github.com/hrc2/blossom-public). 
Additional work here present may follow additional license.