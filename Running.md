## First Steps – Configure Running Environment

Install  Ubuntu (tested on Ubuntu 24.04)  if you haven't done so, and, if you haven’t done so already. Then:

1. Install git

   ```bash
   sudo apt install git
   ```

2. Clone the repo:

   ```
   git clone --recurse-submodules https://github.com/DiogoSaraiva/blossom-lasige-research
   ```

3. Install Python 3.11 (with pyenv for instance) and create a virtualenv

   ```bash
   curl https://pyenv.run | bash
   source ~\.bahsrc
   pyenv install 3.11
   pyenv virtualenv 3.11 blossom
   cd blossom-lasige-research
   pyenv local blossom
   ```

   4. ###### Run the _whole thing_

   ```bash
   python start.py
   ```

   