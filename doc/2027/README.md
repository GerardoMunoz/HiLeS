**Your request in English:** “Could you explain the graphical components and then explain the example?”

Yes. I will first describe the graphical notation based on your definitions, and then explain how the window-cleaning example uses those components.

# 1. Graphical components

Your notation combines Petri net elements with data connections and functional components.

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

![?](images/example_clean_window.png)


# 2. Window-cleaning example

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

**One observation:** I understand `nextPosition` as the component responsible for both calculating the next cleaning position and deciding when the entire window has been covered. This is a useful abstraction because it keeps the geometric algorithm separate from the Petri net that coordinates the robot.

Your example is therefore not simply a Petri net for cleaning a window. It demonstrates how HiLeS combines Petri nets, data connections, and encapsulated functional components in a single executable model.

