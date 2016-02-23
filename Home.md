Alert - won't work for manual calibration since doing away with the Combination/ and calibrated.ms structure. Will fix soon.
## How to Use:

## Python Setup:

(Bash) Open your .profile.personal and add this line:

    export PYTHONPATH=${PYTHONPATH}:/users/elastufk/Documents/Python/DR

in CASA:

Go to ~/.casa/ and open up your init.py file. Add these lines:

    sys.path.append("/users/elastufk/Documents/Python/DR/")
    import script_generator_CASA as sg

## Running in CASA:

Open CASA. Go to the top level directory of your reduction, ie /lustre/naasc/elastufk/Reduce_00001 .

type:

    sg.generate('name_of_your_SB')

If you'd rather not cd, input the path to your reduction directory too:

    sg.generate('name_of_your_SB', '/lustre/naasc/elastufk/Reduce_00001')

If the .aot file is in that directory, that's all you have to enter. Otherwise you will be prompted to input its location and file name. The option comments=False turns off the comments to the data reducer.

## Running the script generator by itself:

Start python or ipython

type: 

    import script_generator as sg
    sg.generate('name_of_your_SB')

The SB name should be exactly as it appears on your SCOPS or NADR ticket. The script will search for your data directory structure beginning in the present working directory. Optional arguments include the reduction directory, eg sg.generate('NGC6357__a_03_7M','/lustre/naasc/elastufk/Reduce_00001') . The directory is the top level of where your ms's are stored - for imaging, the folder above sg_ouss_id/ and for manual calibration, the folder above Imaging/ , Combination/, and Calibrated_XXX . If you want to turn off the comments to the data reducer, use sg.generate('NGC6357__a_03_7M','/lustre/naasc/elastufk/Reduce_00001', comments= False)

If the ALMA OT file (ex. 2013.1.00001.S_v1.aot) is not in the project directory (ex. Reduce_00001), you will be prompted to enter the complete path and file name of the .aot file. 

If this is a manual calibration assignment, you may be prompted to enter the MOUS code, again exactly as it appears on the SCOPS or NADR ticket.

After running successfully (hopefully!), Python will output:

    Your custom scriptForImaging.py is in /lustre/naasc/elastufk/
    Reduce_00001/sg_ouss_id/group_ouss_id/member_ouss_id/calibrated

Open up the script and let me know if anything needs to be fixed or was generated incorrectly!

##Generate the imaging script template (Under construction)

In CASA:

     sg.generate('template')

or

     sg.generate('Template')

or 

     sg.generate('some_dummy_SB_name', template = True)

##Generate scriptForImaging_prep and scriptForImaging 
This is now the default setting. Two scripts will be generated. To turn it off, use the option split=False