# Thresholding

## Purpose

Determine whether a monitored quantity meets a given threshold and report the status changes.

## Principle

If you start monitoring a quantity with threshold t and invoke increase t+1 times will get a changed status. If you keep increasing the status will not change, but if you immediately decrease the status changes again.

## Types

```types
external Quantity
  The quantity being monitored.

Status is OK or ABOVE
```

## State

```state
a set of Monitored Quantities with
  a threshold Number
  an amount Number
  a Status
```

## Actions

```actions
start(quantity: Quantity, threshold: Number)
  where
    quantity is not yet in Monitored, threshold is non negative
  then
    add quantity to Monitored with the given threshold, amount 0 and status OK

increase(quantity: Quantity) : returns (changed: Boolean)
  where
    quantity is in Monitored
  then
    add one to the amount of quantity
    if status is OK and amount is above threshold update status to Above and return changed True.
    if status is OK and amount is below or equal to threshold return changed False.
    if status is ABOVE return changed False

decrease(quantity: Quantity) : returns (changed: Boolean)
  where
    quantity is in Monitored and its amount is above 0
  then
    remove one to the amount of quantity
    if status is ABOVE and amount is below or equal to threshold update status to OK and return changed True.
    if status is ABOVE and amount is above threshold return changed False.
    if status is OK return False.

stop(quantity: Quantity)
  where
    quantity is in Monitored
  then 
    remove quantity from Monitored
```
