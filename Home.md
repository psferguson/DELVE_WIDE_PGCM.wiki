Welcome to the DELVE_WIDE_PGCM wiki



### Updates Made:
* DELVE_Calib_fileimgexp_query_fnal.py query has ra and dec limits now


### Updates to make for DELVE_WIDE_PGCM:
* What format does data need to be in at output
* Longer term, it'd probably be better to just pass around DELVE_Calib_expimgfileinfo_fnal.csv and have each script look up FILEPATH instead of just globbing the contents of Downloads.
* Automating calib call:
--------------------------
The basic idea here would be to create a file with the following columns 
ramin ramax decmin decmax

each row would be the definition for one of your regions (how to divide up the footprint is left as an exercise to the ...)

Then, you could write a simple wrapper script (I'd do it in python, but whatever you want) that would take that file as an input and would loop through each row/band and call:

for ramin, ramax, decmin, decmax in rows:
  for band in filterbands:
    logfile=f"{ramin}_{ramax}_{decmin}_{decmax}_{band}.log"
    cmd = f"csub -o {logfile} runAll.bash -a {ramin} -b {ramax} -c {decmin} -d {decmax} -e {band}"
    subprocess.check_call(cmd,shell=True)

The 'csub' script is a little wrapper around condor that I wrote. You can install yourself from here:
https://github.com/kadrlica/batchtools

or just link to:
export PATH=~kadrlica/bin:$PATH

-Alex