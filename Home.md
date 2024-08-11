Welcome to the DANC_spm_python wiki!

# Compilation instructions

Make sure you are using the DANC lab fork of [spm_dev](https://github.com/danclab/spm).

1. Copy `spm_make_standalone.m` to `spm_dev/config`. Edit the file to include the correct paths to `convert_ctf_fif_to_spm.m` and `spm_eeg_smoothmesh_multilayer_mm.m`, and `spm_my_defaults.m` in the call to mcc at the end. If you want to add any other functions that should be available from python, add them here.

2. Make sure there are no `startup.m` files in your path or in `~/matlab`

3. Compile using Matlab R2019a. Run:
```
spm eeg;
spm_make_standalone('<DANC_spm_python path>/spm');
```
where `<DANC_spm_python path>` is the path to the code from this repository

4. In `<DANC_spm_python path>/spm/spm_standalone` run
```
bysp s spm_standalone.ctf 16
```

5. Delete `spm_standalone.ctf`

6. For some reason, the matlab compiler puts R2019a as the version for spm. Change `spm/setup.py` so that the version is 9.6