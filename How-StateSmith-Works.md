The below diagram helps explain how StateSmith turns a diagram file into state machine C99 code.

![image](https://user-images.githubusercontent.com/274012/218192250-f4b4b814-3cbe-462e-bc1a-02c68b9d6488.png)

## Step 1
First, a diagram file (draw.io, yEd, PlantUML) is parsed into simple diagram objects. This intermediate step makes it relatively easy to add new diagram parsers to StateSmith.

```c#
public class DiagramNode
{
    public string id, label;
    public DiagramNode? parent;
    public List<DiagramNode> children;
}

public class DiagramEdge
{
    public string id, label;
    public DiagramNode source;
    public DiagramNode target;
}
```

## Step 2
The diagram objects are converted into state machine vertices which may be one of the following types (as of StateSmith 0.7.11):

![image](https://user-images.githubusercontent.com/274012/218194239-c69ed4e8-0526-4bd5-90de-6f4a7a4b0261.png)

```c#
public abstract class Vertex
{
    public string DiagramId;
    public Vertex? Parent;
    public List<Vertex> Children;
    public List<Behavior> Behaviors;
    public List<Behavior> IncomingTransitions;
}
```

## Step 3
The root vertices are then searched for the StateMachine Vertex to use (diagrams can define more than 1).

## Step 4
The StateMachine Vertex is then transformed to support various features.

```
RemoveNotesVertices,
SupportRenderConfigVerticesAndRemove,
SupportParentAlias,
SupportEntryExit,
SupportPrefixingModder,
SupportHistory,
SupportOrderAndElse,
Validation1,
DefaultUnspecifiedEventsAsDoEvent,
AddUsedEventsToSm,
FinalValidation,
```