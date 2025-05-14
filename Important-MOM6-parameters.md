# Tides

## TIDE_REF_DATE

`TIDE_REF_DATE` sets a date used in the calculation of the tides. In most cases, it is an arbitrary date and can be set to any fixed value near the start of the model run. In less common cases where the phases in the tidal boundary condition date are specified relative to a certain date, `TIDE_REF_DATE` should be set to this date. 

Example: `TIDE_REF_DATE = 1993, 1, 1`

## TIDE_NODAL_REF_DATE

`TIDE_NODAL_REF_DATE` sets the date used to calculate the amplitude and phase modulation factors for the 18.6 year nodal variation of the tide. Generally, it is set to the middle of the current model year and is updated every time the model starts a new year using `#override`.

Recommended value: `${year},7,2`.