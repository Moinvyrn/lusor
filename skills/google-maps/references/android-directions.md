# Directions, transit and stops on Android

Use this on Android for a travel time, a transit trip or a route with
stops. The labels differ from the iPhone guide.

## Open the route with a link

Open a directions link instead of filling in the fields:

`https://www.google.com/maps/dir/?api=1&origin=Utrecht+Centraal&destination=Rotterdam+Centraal&travelmode=driving`

- `travelmode` is `driving`, `transit`, `walking` or `bicycling`.
- Put stops between the start and the destination in `waypoints`. Separate
  several stops with `%7C`.
- Read the start, stops and destination back from the screen. Two or more
  stops collapse into a row such as "2 stops". Tap it to see their names.
- A vague name such as "Springfield" opens a list of places instead of a
  route. Pick one only if the task makes clear which, otherwise ask.

## Clear leftover route options

Avoid tolls, highways and ferries stay on after the app is closed and apply
to every later drive. Before you report a driving time, look for a checked
chip such as "Avoid highways" or "Avoiding highways".

If the task didn't ask for it, the time is wrong for a normal drive. Say
that the setting is on. If you may change it, open Options, tap the row that
reads "Avoid highways, ON", check that it reads OFF, tap Close and read the
route again. If the task needs an option turned on, turn it off again when
you finish.

## Read the right travel mode

- Each mode tab's label holds the mode and its time, such as "Walking mode:
  34 minutes". The time changes, so find the tab by the start of its label
  in a fresh snapshot and tap its ref. The visible text is only the time,
  and two tabs can show the same one.
- Check that the tab you want is selected before you read anything. Transit
  doesn't support stops: its tab reads "not available", and a transit link
  with stops opens the driving route without a warning. For transit with a
  stop, look up each leg on its own and say so.
- The other routes drawn on the map, and their times, are missing from the
  screen tree. Take a screenshot when the task asks to compare routes.

## Read a transit trip

- The time on the Transit tab belongs to the first trip listed, which may
  not be the fastest. Read every trip under "Public transport" before you
  call one the fastest.
- Departure and arrival times are in the local time of the trip. The "Leave"
  chip and the Arrive time on the Walk card use the phone's clock. When the
  phone is in another time zone, don't mix the two, and name the time zone
  you report.
- Walk and Ride service cards sit in the same list. They aren't transit.

## Add a stop by hand

"Add stops" searches for places along the route. To add a named place, open
the Overflow menu and tap "Edit stops".

1. Tap the blank "Choose destination" row, type the place, press Enter and
   tap the matching suggestion. Enter alone doesn't add it.
2. The new place goes last, so it is now the destination. Swipe from its
   "Drag stop" handle to the handle of the row it should replace.
3. Read the order again, then tap Done.

Tap Preview only when the task asks to step through the route.
