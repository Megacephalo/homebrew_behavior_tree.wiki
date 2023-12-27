Here are the Class-Responsibility-Collaborator charts for the classes. Note that there are a few that are not implemented in the project as I find some classes no longer needed as I develop along or not yet have the time to define them.

| Class            | Status  |
|------------------|---|
| Responsibilities | The status of a node. The states are: Success, Failure, Running, Waiting (with duration of custom types)  |
| Collaborators    | All nodes |

| Class            | TreeNode  |
|------------------|---|
| Responsibilities | Serve as the template for different node types. The common methods on all these nodes are: tick(), onEvent()  |
| Collaborators    | all the derived node types, Blackboard, Status  |

| Class            | ParallelNode  |
|------------------|---|
| Responsibilities | Node that parallelize its children nodes  |
| Collaborators    | TreeNode, Blackboard  |

| Class            | FallbackNode  |
|------------------|---|
| Responsibilities |   |
| Collaborators    | TreeNode, Blackboard  |

| Class            | SequenceNode  |
|------------------|---|
| Responsibilities |   |
| Collaborators    | TreeNode, Blackboard  |

| Class            | DecoratorNode  |
|------------------|---|
| Responsibilities |   |
| Collaborators    | TreeNode, Blackboard  |

| Class            | ActionNode  |
|------------------|---|
| Responsibilities |   |
| Collaborators    | TreeNode  |

| Class            | ConditionNode  |
|------------------|---|
| Responsibilities |   |
| Collaborators    | TreeNode  |

| Class            | Blackboard  |
|------------------|---|
| Responsibilities | Hold the dictionary or std::unordered_map to hold parameters in the form of key-value pairs  |
| Collaborators    | All nodes  |

| Class            | BehaviorTree  |
|------------------|---|
| Responsibilities | The instance to arm up the necessary nodes. Creates the blackboard. The instance to start the root node’s tick in order to kick-off the chain-reaction. Can toggle the run mode: once, cycling, determined number of times. Should be the base class to any specifically customized behavior tree. Should have its own name to easily being called. Should be able to be run individually or be integrated into other Behavior tree as the latter’s sub-tree.  |
| Collaborators    | All nodes  |

| Class            | ScriptParser  |
|------------------|---|
| Responsibilities | Let’s make it simple. We will use YAML taking advantage of its hierarchical arrangement to define the tree and its nodes
Build up the rrequested BT  |
| Collaborators    | BehaviorTree  |

| Class            | NodeFactory  |
|------------------|---|
| Responsibilities | Create the corresponding node instance upon request following the open-close and single-responsibility principles. Most probably this is a simple factory not an abstract one as yet  |
| Collaborators    | TreeNode, BehaviorTree  |

| Class            | BT_GUI  |
|------------------|---|
| Responsibilities | Offer a GUI interface for user to visualize the tree Allow user to modify the tree nodes’ graphically and the current tree will be sync up in the YAML script file |
| Collaborators    | BehaviorTree, Script_parser  |