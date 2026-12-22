# 1. Graphical components

The notation combines Petri net elements with data connections and functional components.

### 1.1 Places

Places are represented by **circles**.

They represent the states or conditions of the Petri net and can contain tokens. The tokens represent the current marking of the net.

### 1.2 Transitions

Transitions are represented by **black rectangular bars**.

They represent events or operations that change the marking of the Petri net.

### 1.3 Pre-arcs

Pre-arcs connect a Place to a Transition (P → T).

They are represented by **dotted-dashed lines**.

They indicate the input relationships required for a transition to fire.

### 1.4 Post-arcs

Post-arcs connect a Transition to a Place (T → P).

They are represented by **short-dashed lines**.

They indicate the output relationships produced when a transition fires.

### 1.5 Boolean and categorical arcs

These are represented by **continuous lines**.

Unlike Pre-arcs and Post-arcs, they represent data connections. They transport Boolean or categorical values between components.

The Boolean and categorical connectors have their own graphical icons, allowing them to be distinguished from ordinary Petri net connections.

### 1.6 SH component

The SH (Sample-and-Hold) acts as a single graphical component representing a memory unit used to store variables.

Although it appears as one component in the diagram, its internal structure contains:

- One Place.
- One Transition.

This internal Petri net structure represents the memory operation.

### 1.7 Tokenizer function

The Tokenizer is a functional component that also has an internal Petri net structure:

- One Place.
- One Transition.

It represents the mechanism for converting or processing information into tokens within the model.

The important point is that both SH and Tokenizer encapsulate internal Petri net elements, presenting a single graphical component at the external level.

---





# 2. Window-cleaning example

![?](images/example_clean_window.png)

The example represents a robot cleaning a window using two arms and a camera.

The model combines Petri net control flow with data connections to coordinate the operations.

## 2.1 Initial state

The process starts at the `ini` Place.

The initial transition activates the camera operation:

`camera.detectwindow`

The camera detects the window and returns three pieces of information:

- `origin`: coordinates of one corner of the window.
- `position`: position information used by the robot.
- `size`: width and height of the window.

These values are distributed through the continuous data connections.

## 2.2 Initial cleaning operation

The model activates:

`righthand.MoveAndSpray`

This operation commands the right arm to move and apply the cleaning liquid.

The camera also executes:

`camera.ConfirmRightMS`

This operation verifies the corresponding action.

The Petri net connections coordinate these operations and their completion.

## 2.3 Calculate the next cleaning position

The central component is:

`nextPosition`

It receives the geometric information about the window and the robot's `actualposition`.

It calculates:

- `nextposition`: the next position to be cleaned.
- `end`: a Boolean indicating whether the window-cleaning process has finished.

This is particularly important because `nextPosition` encapsulates the geometric calculation and the iteration logic.

The rest of the Petri net does not need to know how the next position is calculated.

## 2.4 Coordinated arm operations

The model then activates two operations:

**Left arm**

`lefthand.MoveAndCircle`

The left arm executes the circular movement.

The camera executes:

`camera.ConfirmLeftMC`

to verify the operation.

**Right arm**

`righthand.MoveAndSpray`

The right arm performs the movement and spraying operation.

The camera executes:

`camera.ConfirmRightMS`

to verify it.

The Petri net coordinates both arms and the corresponding camera operations.

## 2.5 Iteration and termination

After the operations are completed, the model uses the calculated `nextposition` to continue the cleaning process.

The `end` Boolean indicates whether the entire window has been covered.

The `not` component evaluates the negation of this condition.

Consequently:

- If `end = false`, the process continues with another cleaning position.
- If `end = true`, the process reaches the termination condition.

---

# 3. Architectural interpretation

I think the example illustrates three important characteristics of HiLeS:

| Element | Responsibility |
|---|---|
| Petri net | Coordinates operations, synchronization, and execution flow. |
| Functional components | Encapsulate operations such as camera detection, arm movement, and position calculation. |
| Data connections | Transport geometric information, Boolean conditions, and categorical values. |

There is also an important distinction between the external and internal representations of a component.

For example, `righthand.MoveAndSpray` can be represented as a single component in the main model, even though its implementation may involve several internal operations.

---



# 4. HiLeS Object-Oriented Example: Pub/Sub Node

![?](images/example_Node_class.png)


This example illustrates how HiLeS combines Object-Oriented Programming (OOP), Petri nets, categorical data flow, and execution multiplicity to represent a simple Publish/Subscribe (Pub/Sub) communication mechanism.

The example defines a `Node` class with three main components:

- A constructor (`__init__`) that initializes the node.
- A `subscribe()` method that registers callbacks associated with a topic.
- A `publish()` method that invokes all callbacks registered for a given topic.

Each method has its own graphical HiLeS network describing its behavior.

## 4.1. Class Definition

The outer rectangle represents the scope of the `Node` class. It contains the Python imports, class declaration, method declarations, and their corresponding graphical behavioral models.

The class imports:

```python
import json
import random
import hiles
```

The `random` module is used to generate a node identifier, while `hiles` provides the callback invocation mechanism.

## 4.2. Constructor: `__init__()`

The constructor is defined as:

```python
def __init__(
    self,
    prefix: UTF8 = "HiLeS/robot0/",
    node_name: UTF8 = ""
) -> None:
```

Its purpose is to initialize the node's identity and its subscription database.

### Node name generation

The graphical network implements the following logic:

1. Receive the `prefix` and `node_name` parameters.
2. Generate a random unsigned 32-bit integer.
3. Convert the generated integer into a UTF8 string.
4. Use a logical OR operation to select the node name:
   - If `node_name` is not empty, use the supplied name.
   - Otherwise, concatenate `prefix` with the generated identifier.

Conceptually:

```python
generated_name = str(random.randint(0, 2**32 - 1))

self.node_name = node_name or (prefix + generated_name)
```

### Subscription database initialization

The constructor also initializes the `subscriptions` attribute:

```python
self.subscriptions: DICT<UTF8, ARRAY<I32>> = {}
```

This dictionary associates each topic with an array of callback identifiers.

Its type is:

```text
DICT<UTF8, ARRAY<I32>>
```

Where:

- `UTF8` represents the topic name.
- `ARRAY<I32>` represents the callback identifiers registered for that topic.

The dictionary is initially empty.

## 4.3. Subscribe Method

The method declaration is:

```python
def subscribe(topic: UTF8, callback_id: I32):
```

Its purpose is to associate a callback identifier with a topic.

The graphical network implements:

```python
subscriptions[topic].append(callback_id)
```

The operation works as follows:

1. Receive the topic and callback identifier.
2. Access the corresponding entry in `subscriptions`.
3. Append the callback identifier to the topic's array.
4. Complete the method execution.

If the topic does not exist, the dictionary access creates an empty array for that key before appending the callback identifier.

For example, after the following registrations:

```python
subscribe("temperature", 101)
subscribe("temperature", 102)
subscribe("pressure", 103)
```

The dictionary contains:

```python
{
    "temperature": [101, 102],
    "pressure": [103]
}
```

The subscription database is a shared class attribute: different method executions can access and modify the same stored information.

## 4.4. Publish Method

The method declaration is:

```python
def publish(topic: UTF8, msg: I8*n2):
```

Its purpose is to dispatch a message to every callback registered for the specified topic.

The graphical network performs two main operations:

1. Retrieve the callback identifiers associated with the topic.
2. Invoke the callback associated with each identifier.

Conceptually:

```python
for callback_id in subscriptions[topic]:
    hiles.call_id(callback_id, msg)
```

### Execution multiplicity

An important feature of this example is the use of HiLeS multiplicity notation.

The subscription lookup produces:

```text
callback_id*n1
```

This represents `n1` callback identifiers.

The functional block:

```python
hiles.call_id(callback_id, msg)
```

is also associated with the multiplicity `*n1`.

Consequently, HiLeS creates `n1` independent execution instances of the functional operation.

Each instance receives:

- One callback identifier.
- The complete message argument.

The message has the type:

```text
I8*n2
```

Here, `n2` represents the multiplicity of the message data. It does not determine the number of callback invocations.

Therefore, the execution semantics are:

$$\forall i \in \{1,\ldots,n1\}:
\quad hiles.call\_id(callback\_id_i,msg)$$

Each callback receives the same message, independently of the number of elements contained in it.

If no callbacks are registered for the topic, the operation produces zero callback invocations.

### Distinguishing data multiplicity from execution multiplicity

This example illustrates an important distinction in HiLeS:

| Notation | Meaning |
|---|---|
| `I8*n2` | A categorical value containing `n2` elements |
| `callback_id*n1` | `n1` callback identifiers |
| `*n1` on a functional block | `n1` independent execution instances |

The number of elements in an input argument does not automatically determine the number of functional executions.

Instead, execution multiplicity is explicitly represented in the graphical model.

## 4.5. Independent Method Execution and Shared State

The three methods belong to the same `Node` object, but each has its own behavioral network and control-flow path.

The constructor initializes the shared subscription database. The `subscribe()` method modifies it, while `publish()` reads it to determine which callbacks must be invoked.

Importantly, the methods do not need to merge their control-flow paths just because they access the same attribute.

Each method maintains its own execution and return behavior.

This illustrates how HiLeS can represent:

- Shared object attributes.
- Independent method execution.
- Multiple accesses to shared categorical data.
- Multiple functional executions generated from a single graphical operation.

## 4.6. What This Example Demonstrates

The `Node` example illustrates several important HiLeS capabilities:

1. **Graphical Object-Oriented Programming:** Class declarations, attributes, methods, and method behaviors are represented within a common graphical scope.
2. **Typed categorical data:** Method parameters and attributes have explicit categories.
3. **Shared state:** Multiple methods can access and modify the same dictionary.
4. **Implicit collection initialization:** Accessing a previously undefined dictionary key creates an empty array.
5. **Execution multiplicity:** A single functional block can represent multiple independent executions.
6. **Separation of data and execution multiplicity:** The size of a message does not determine how many callbacks are invoked.
7. **Independent method control flow:** Each method retains its own execution and completion path.

Together, these features demonstrate how HiLeS can describe object-oriented and event-driven software using graphical Petri net models, without requiring explicit graphical loop structures.


# 5. Scheduler class

![?](images/example_Scheduler_class.png)


The `Scheduler` class manages the execution of registered tasks according to their individual execution periods. It maintains an ordered collection of task identifiers and periodically checks whether each task is due for execution.

The class is represented in HiLeS as an object whose persistent state is stored in Sample and Hold (SH) components, while its methods are implemented as independent Functional Blocks.

## 5.1. Attributes

- **tasks**: An array of `USIZE` values containing the identifiers of registered Task objects. The identifiers allow the Scheduler to access the corresponding object instances through `hiles.obj_id()`.

The array is initialized as empty:

```python
self.tasks: ARRAY<USIZE> = []
```

## 5.2. Methods

### `__init__()`

Initializes the Scheduler instance and creates an empty array for storing task identifiers.

### `add(task_id: USIZE)`

Registers a Task object in the Scheduler.

The method:
1. Appends the task identifier to the `tasks` array.
2. Sorts the array according to the priority of the corresponding Task objects.

This ordering determines the sequence in which tasks are considered for execution.

### `run()`

Implements the scheduling cycle.

The method continuously performs the following operations:

1. Reads the current system time using `time.ticks_ms()`.
2. Iterates over the registered task identifiers.
3. Uses an array FILTER operation to evaluate whether each task is due for execution. The condition is:

   ```python
   time.ticks_diff(
       now,
       hiles.obj_id(task_id).next_run
   ) >= 0
   ```

4. The FILTER operation produces an array containing the identifiers of tasks whose execution deadlines have arrived.
5. A MAP operation invokes the `update()` method on each selected Task object.
6. Performs garbage collection using `gc.collect()`.
7. Waits for 1 ms using `time.sleep_ms(1)` before starting the next scheduling cycle.

The FILTER operation uses a diamond-shaped decision component. Its Boolean outputs distinguish tasks that satisfy the execution condition from those that do not. The true branch supplies the selected task identifiers to the MAP operation; the false branch does not invoke the task update operation.

An empty task array, or an empty FILTER result, is handled without requiring any task invocation. The array operations complete normally, allowing the scheduling cycle to continue.

### `stats()`

Collects the execution statistics of all registered tasks.

For each Task object, the method retrieves its metrics through `task.metrics.stats()` and adds its configured execution period. The resulting information is organized in a dictionary indexed by task name.

## 5.3. Graphical implementation

The HiLeS representation separates the scheduling behavior into three main mechanisms:

- **Persistent state:** The SH component stores the array of registered task identifiers.
- **Conditional selection:** FILTER evaluates the execution-time condition for each task and selects the identifiers of tasks that are due.
- **Method invocation:** MAP applies the `update()` method to each selected Task object, resolving its identifier through `hiles.obj_id()`.


# 6. Periodic Tasks and Watchdog Monitoring

![?](images/example_Task_WatchDog_class.png)




This chapter presents an embedded monitoring application modeled in HiLeS using three classes: `Task`, `WatchdogTask`, and `OLED`.

The application demonstrates how HiLeS represents object-oriented inheritance, periodic task execution, event-driven communication, persistent object attributes, and hardware interaction.

The three classes have distinct responsibilities:

- **Task:** Defines the common interface and scheduling information shared by periodic tasks.
- **WatchdogTask:** Inherits from `Task` and periodically publishes system memory statistics.
- **OLED:** Inherits from `Task`, subscribes to watchdog messages, and displays the received information on an OLED screen.

The application uses a Node-based communication mechanism to exchange information between the Watchdog and OLED objects.

## 6.1. Task Class

The `Task` class defines the common behavior of periodically executed objects. It provides the timing information required by the Scheduler to determine when a task should execute.

The class declares two persistent attributes:

| Attribute | Category | Description |
|---|---|---|
| `period_ms` | `U32` | Execution period in milliseconds. |
| `next_run` | `U32` | Scheduled time for the next execution. |

The constructor receives the execution period, which defaults to 1000 milliseconds:

```python
def __init__(self, period_ms: U32 = 1000) -> None:
```

It initializes the task's scheduling information using the system tick counter.

The class also provides three methods:

### 6.1.1. `set_next_run()`

```python
def set_next_run(self, next_run: U32) -> None:
```

Updates the scheduled time of the next execution.

This method allows the Scheduler to reschedule a task after its execution.

### 6.1.2. `get_period_ms()`

```python
def get_period_ms(self) -> U32:
```

Returns the task's execution period.

### 6.1.3. `get_next_run()`

```python
def get_next_run(self) -> U32:
```

Returns the scheduled time of the next execution.

These methods provide controlled access to the scheduling attributes through the object's interface.

The `Task` class establishes a common interface for derived classes. Each specialized task inherits its timing attributes and methods while implementing its own `update()` behavior.

## 6.2. WatchdogTask Class

The `WatchdogTask` class inherits from `Task` and periodically publishes system monitoring information.

Its constructor receives a Node reference and an execution period:

```python
def __init__(
    self,
    node: Node,
    period_ms: U32
) -> None:
    super().__init__(period_ms)
```

The call to `super().__init__(period_ms)` initializes the inherited scheduling attributes.

The `node` argument provides access to the communication interface. By receiving an existing Node object, the Watchdog does not need to create or import another communication instance.

### 6.2.1. Update Method

The `update()` method implements the Watchdog's functionality.

Whenever the Scheduler invokes this method, it collects the current system memory information:

```python
stats = {
    "mem_free": gc.mem_free(),
    "mem_alloc": gc.mem_alloc(),
    "uptime_ms": time.ticks_ms()
}
```

The collected information contains:

| Field | Category | Description |
|---|---|---|
| `mem_free` | `USIZE` | Available memory. |
| `mem_alloc` | `USIZE` | Allocated memory. |
| `uptime_ms` | `USIZE` | Current system tick count in milliseconds. |

The statistics dictionary is serialized into JSON and encoded as UTF-8:

```python
msg = json.dumps(stats).encode("utf-8")
```

Finally, the message is published through the Node:

```python
self.node.publish(
    "watchdog/stats",
    msg
)
```

The topic `watchdog/stats` identifies the information being published.

The Watchdog therefore acts as a periodic producer of monitoring information. It does not need to know which objects are subscribed to the topic.

## 6.3. OLED Class

![?](images/example_OLED_class.png)

The `OLED` class also inherits from `Task`. Its responsibility is to receive watchdog statistics and present them on an OLED display.

Unlike the Watchdog, which periodically publishes information, the OLED combines two execution mechanisms:

- Event-driven execution to receive new watchdog messages.
- Periodic execution to refresh the display.

Its constructor receives a Node reference, an I²C interface, and an execution period:

```python
def __init__(
    self,
    node: Node,
    i2c: I2C,
    period_ms: U32 = 100
) -> None:
```

It initializes the OLED display using the SSD1306 driver and subscribes to the watchdog topic:

```python
node.subscribe(
    "watchdog/stats",
    self.on_watchdog_stats
)
```

The subscription registers `on_watchdog_stats()` as the callback associated with incoming messages.

### 6.3.1. Message Reception

The callback receives the serialized watchdog message:

```python
def on_watchdog_stats(
    self,
    msg: I8*n
) -> None:
```

It decodes the JSON message:

```python
self.stats = json.loads(msg)
```

The resulting dictionary is stored in the persistent `stats` attribute, represented by an SH component in the HiLeS diagram.

The stored information contains the latest available values of `mem_free`, `mem_alloc`, and `uptime_ms`.

The callback does not directly update the OLED display. Its responsibility is limited to receiving and storing the information.

### 6.3.2. Periodic Display Update

The `update()` method is periodically invoked by the Scheduler.

It reads the latest statistics from the `stats` attribute:

```python
mem_free = self.stats["mem_free"]
mem_alloc = self.stats["mem_alloc"]
uptime = self.stats["uptime_ms"] // 1000
```

The method then clears the display, writes the monitoring information, and refreshes the OLED:

```python
self.oled.fill(0)

self.oled.text(
    "Free: {} B".format(mem_free),
    0, 22
)

self.oled.text(
    "Alloc: {} B".format(mem_alloc),
    0, 34
)

self.oled.text(
    "Uptime: {} s".format(uptime),
    0, 46
)

self.oled.show()
```

The display is refreshed independently of the arrival of watchdog messages. If no new message arrives, the OLED continues displaying the most recently received statistics.

## 6.4. Class Inheritance and Graphical Representation

The application illustrates how HiLeS represents class inheritance.

Both `WatchdogTask` and `OLED` inherit from `Task`.

The derived classes invoke the parent constructor through:

```python
super().__init__(period_ms)
```

This operation initializes the inherited scheduling attributes.

Graphically, the parent class and its methods are represented by the `Task` class diagram, while the derived classes have their own graphical representations.

The inherited attributes and methods remain part of the derived object. The derived classes extend the base class with their own attributes and behavior.

The inheritance relationship can be summarized as:

```text
              Task
             /    \
            /      \
           v        v
    WatchdogTask   OLED
```

The `Task` class provides the common scheduling interface, while each derived class defines its specialized behavior through its `update()` method.

## 6.5. Interaction Between the Classes

The three classes cooperate through the Scheduler and the Node communication mechanism.

The execution can be summarized in the following steps:

1. The application creates the `WatchdogTask` and `OLED` objects.
2. Both objects initialize their inherited scheduling information through the `Task` constructor.
3. The OLED subscribes to the `watchdog/stats` topic.
4. The Scheduler periodically invokes the Watchdog's `update()` method.
5. The Watchdog collects system memory statistics, serializes them, and publishes the resulting message.
6. The Node delivers the message to the OLED callback.
7. The callback decodes the JSON message and updates the persistent `stats` attribute.
8. The Scheduler periodically invokes the OLED's `update()` method.
9. The OLED reads the latest statistics and refreshes the display.

