https://github.com/ponoor/python-step-series/blob/main/CONTRIBUTING.rst

- Minicondaを起動する
- `conda create -n python-step-series python=3 six virtualenv pytest pytest-cov` （初回）
- `conda activate python-step-series`
- `/python-step-series-git` に移動する
- `/test`の`conftest.py`を編集する
- `tox`

```As for a walkthrough, I'll first have you follow this section in the contributing guide with some variation: https://github.com/ponoor/python-step-series/blob/main/CONTRIBUTING.rst#code-contributions
Just walk through it normally unless otherwise specified below:

- Please use Miniconda (you can install Miniconda by clicking on the blue "Miniconda" text)
- Under "Clone the repository":
  - Skip steps 1 and 2, and instead run git clone https://github.com/ponoor/python-step-series.git for step 3 (run the second cd command as normal)
- Stop after finishing the "Clone the repository" section

Next, you'll need to checkout the 0.0.2 branch and then configure your homing presets and networking for the board.
The presets for the STEP800 can be found in this location: tests\step800\conftest.py (STEP400 presets are in the step400 directory conftest.py file)
Change the presets in the HomingPresets class as needed. Any that are currently None need to be configured (otherwise homing tests will be skipped). Please keep run_motor set to False. I am still waiting for a power supply for my motors to arrive to test the sanity of other configurations in the test suite that may affect the motor configurations. I want to avoid ruining any hardware because of the arbitrary configurations (you can, of course, change configurations according to your own intuition and documentation; they're scattered in each file, so you might have to do some searching).
Change the ip address presets in the device function around line 30.

Now with everything configured, you should be ready to test. Please make sure the python-step-series conda environment is activated. You should see something like (python-step-series) at the beginning of the input line. Then, when ready, type tox into the command line and everything should start running.
```