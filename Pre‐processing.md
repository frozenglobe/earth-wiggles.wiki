1. Why it is necessary to parallelise
2. prepropipe.py - a scalable, modular multiprocessing pipeline in Python
3. Steps in pre-processing
4. A dive into response removal
5. Known issues with station inventories
6. What happens to the data next?

Old code is slow and ObsPy infrastructure has changed. Also Python 2 is deprecated at this point. 

# `prepropipe.py` - a scalable, modular multiprocessing pipeline in Python

# Response removal
* Basically a transfer function which translates the count recorded on the seismometers, to real displacement/velocity/acceleration
* Seismometers are usually either accelerometers or record velocity
* The response curve is usually linear in log frequency space up until the cut-off frequency at which point it plateaus
* Because we want output in displacement the actual transfer function is the velocity response curve integrated
* In frequency (Fourier) space the trace is then divided by the transfer function (deconvolution). This boosts low frequencies, which is why there is an option to apply a water level, given in dB. Effectively this flattens the response curve under a specified threshold. If there wasn't a water level, the n
* `Trace.remove_response([...])` in ObsPy is the relevant method and takes in an `Inventory` object. When creating the inventory either initialise it from a `Client.get_stations([...], level='response')` call, or `inv.select([...])` if splicing from an existing inventory `inv`. 

## Applying response removal on `Trace` vs `Stream` objects
* imo better to do on `Trace` objects because error handling is easier. If you were to apply on a stream then you would have to search the existence of each component, for example if `st` is a `Stream` object
```
check = 0
for cmp in ['Z', 'E', 'N']:
    try: st.select(component=cmp)
    except: check += 1
if check > 0: raise '...'
```
and this is complicated by that some components will be '1' or '2' if not perfectly aligned with N/E. 


## Known issues with networks/data centres
* GB network hosted on BGS missing sensor data (and possibly response data)
* PL network hosted on GEOFON
* Temporary arrays, e.g. 7Y network hosted on UIB-NORSAR missing channel azimuth and dip

Metadata changes, where the available channels are e.g. HH?, but in a previous download for some inexplicable reason the server returned LH?, and so when running metadata updates from an ObsPy inventory initialised by a get_stations call, the inv.select does not work

## Known ObsPy issues
