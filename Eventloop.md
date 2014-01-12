# EventLoop

Event loop provides an event that is fired in fixed intervals. Plugins can register to this event to invoke recurrent, fixed interval computations, like for example simulation updates.

## Dependecies

### Plugin Dependencies
N/A

### Component Dependencies
N/A

## API

### Events

* **EventLoop.Instance.TickFired:** Fired every _x_ milliseconds. _x_ can be set to an arbitrary value via the Plugin's config file

### Static Functions
N/A

## Service Interface
N/A
