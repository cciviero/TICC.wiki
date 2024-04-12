Steps to download and process seismic data:

A) create a new conda environment with Python3.8 installed in the server (mine named py38dmt). Remember to activate the env: source activate py38dmt)

B) download thee obspyDMT tool (a fully automatic software toolbox for query, retrieval, processing and management of seismological data sets) following the link:

https://github.com/kasra-hosseini/obspyDMT

C) decide the region of study and start downloading the data (from VM). For example, for tomography of Europe I use this command:

nohup obspyDMT --datapath /mnt/data/eu-data --mag_type=Mw --min_mag 5.0 --min_date 2010-01-01 --max_date 2011-01-01 --station_rect=-50/60/20/80 --data_source=all --cut_time_phase P --preset=600 --offset=900 --waveform_format=sac --cha=BHZ,HHZ,SHZ,EHZ --req_parallel —req_np=8 --event_catalog=NEIC_USGS --instrument_correction --parallel_process --process_np=6 --pre_process process_unit_default &

Remember: In order to get the source time function (in the next step) we need to make sure to add the flag --event_catalog=NEIC_USGS, which includes the moment tensor coordinates when available in the catalog list.