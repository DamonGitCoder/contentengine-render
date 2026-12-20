# contentengine-render

Public runner for the daily SA IN 30 bulletin render (public repos get free 4-core GitHub runners).
The engine code is private and is checked out at run time with a read-only deploy key. The `sa-in-30-state`
branch holds the delivery ledger (public news metadata only). Pull-request workflows from forks need approval and
get no secrets.
