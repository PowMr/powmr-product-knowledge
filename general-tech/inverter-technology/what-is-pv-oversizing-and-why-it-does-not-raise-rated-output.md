
title: What is PV oversizing, and why it does not raise rated AC output


# What is PV oversizing, and why it does not raise rated AC output

PV oversizing means designing the array so the total rated panel power is higher than one of the inverter’s rated conversion limits, while staying within the manufacturer’s allowed voltage, current, and array capacity. The inverter’s AC rated output does not increase because of oversizing.

## Possible benefits

In low-light or non-peak periods, a larger array may reach the needed power earlier. Whether surplus power at peak generation can charge the battery, be exported, or is only clipped depends on the unit architecture and operating state at that time.

## Always check together

- Allowed PV capacity per MPPT input and for the whole unit
- String Voc at low temperature must not exceed the equipment limit
- Operating voltage inside the MPPT tracking range; operating input current and short-circuit current limits each satisfied separately
- AC output capability, charging path, and battery acceptance

## Worked example

If a unit clearly allows a 12 kWp array with a 6 kW AC rating (capacity ratio 2), it still cannot continuously deliver 12 kW to AC loads. You also cannot assume it can run 6 kW AC output and 6 kW charging at the same time—check total conversion and power-sharing capability.

## Is it worth doing?

Compare extra module cost, usable annual yield, clipped energy, load timing, and storage conditions. Do not rely on a blanket “+20% more generation” or “panels never reach rated power” claim.

## Model references

For locating existing parameters or gaps only. Listing a model does not mean the feature was verified, or that all listed models share the same capability.

- FU12-248P
- POW-HVM13.2M
