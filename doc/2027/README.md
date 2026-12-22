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


# 6. OLED Class

![?](images/example_OLED_class.png)


The `OLED` class provides a visual interface for monitoring the system's watchdog information. It receives statistics published through a HiLeS Node, stores the latest values, and periodically updates an OLED display using an I²C connection.

This example demonstrates how HiLeS represents an embedded object-oriented application combining event-driven communication, persistent object attributes, and periodic task execution.

## 6.1. Class Overview

The `OLED` class inherits from `Task` and implements three methods:

- `__init__()`: Initializes the OLED display and subscribes to the watchdog statistics topic.
- `on_watchdog_stats()`: Receives and processes watchdog messages.
- `update()`: Periodically refreshes the OLED display using the latest received statistics.

The class receives a `Node` object as a constructor argument. Consequently, it can use the Node's communication interface without importing or creating another Node instance.

The display is initialized through an I²C interface using the SSD1306 driver.

## 6.2. Object Initialization

The constructor receives three arguments:

```python
def __init__(
    self,
    node: Node,
    i2c: I2C,
    period_ms: U32 = 100
) -> None:
```

The `node` argument provides access to the communication system, while `i2c` provides the hardware interface for the OLED display. The `period_ms` argument defines the execution period inherited from the `Task` class.

During initialization, the method:

1. Creates the SSD1306 display instance.
2. Configures the display dimensions.
3. Subscribes to the `watchdog/stats` topic.
4. Registers `on_watchdog_stats()` as the message callback.

The subscription is established through:

```python
node.subscribe(
    "watchdog/stats",
    self.on_watchdog_stats
)
```

The callback registration does not execute the method immediately. It associates the method with future messages published under the specified topic.

## 6.3. Watchdog Statistics Reception

The `on_watchdog_stats()` method is invoked whenever the Node receives a message published under the `watchdog/stats` topic.

Its input is a byte array containing a UTF-8 encoded JSON message:

```python
def on_watchdog_stats(
    self,
    msg: U8*n
) -> None:
```

The method decodes the JSON message:

```python
self.stats = json.loads(msg)
```

The resulting data contains the watchdog information, including:

| Field | Category | Description |
|---|---|---|
| `mem_free` | `USIZE` | Available memory |
| `mem_alloc` | `USIZE` | Allocated memory |
| `uptime_ms` | `USIZE` | System uptime in milliseconds |

The `stats` attribute is represented by a Sample and Hold (SH) component in the HiLeS diagram.

The Hold retains the latest received statistics, allowing other methods to access the information independently of the callback execution.

## 6.4. Periodic Display Update

The `update()` method is periodically executed by the Scheduler according to the task period.

It reads the persistent `stats` attribute and extracts the information required by the display:

```python
mem_free = self.stats["mem_free"]
mem_alloc = self.stats["mem_alloc"]
uptime = self.stats["uptime_ms"] // 1000
```

The method then clears the display, writes the monitoring information, and refreshes the OLED:

```python
self.oled.fill(0)

self.oled.text("Free: {} B".format(mem_free), 0, 22)
self.oled.text("Alloc: {} B".format(mem_alloc), 0, 34)
self.oled.text("Uptime: {} s".format(uptime), 0, 46)

self.oled.show()
```

The display therefore presents the latest available watchdog information whenever `update()` executes.

## 6.5. HiLeS Graphical Representation

The HiLeS diagram represents the class through its constructor and two operational methods.

### Constructor

The constructor graph represents the initialization of the OLED display and the subscription to the `watchdog/stats` topic.

The Node object is received as an input argument. Its reference is used to invoke the subscription method and register the callback.

### Callback

The `on_watchdog_stats()` graph represents the event-driven execution path.

When a message arrives:

1. The message is received through the `msg` input.
2. The JSON decoder processes the message.
3. The resulting dictionary is connected to the `stats` Hold.
4. The Hold retains the most recently received statistics.

### Update

The `update()` graph represents the periodic execution path.

It reads the `stats` Hold, extracts the required values, and invokes the OLED display operations.

The callback and update method are independent execution paths. They communicate through the persistent `stats` attribute rather than through a direct control-flow connection.


