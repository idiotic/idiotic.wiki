The current steps for block allocation are as follows:

# 0. All block modules are imported recursively
Each block module is imported, and any of its top-level dependencies are imported recursively. This ensures that blocks can be instantiated and their checks can be executed.

# 1. Block graph is initialized
All blocks are created and linked to their inputs and outputs. Any inconsistencies in the block graph will cause an error and the affected blocks will not be initialized (a fatal error for non-optional blocks).

# 2. Potential block owners are selected
Each block's resources are queried for a list of potential nodes. If provided, this list only indicates the largest possible set of nodes that _could_ run the block, but does not guarantee that any of them _can_. The intersection of all lists provided by the block's requirements is used in order to narrow down the number of nodes where the allocator will attempt to run the block. It's important to note that these checks are not run on any particular node, so they must be determinable only from the config or other statically available data.

# 3. Random assignment
Each block is assigned, randomly, to one of its potential nodes. If there are no suitable nodes, an `UnassignableBlock` exception is raised, which is fatal unless a block is marked as optional. The node will then attempt to execute the block. The block begins running any resources that require it, waits for them to be initialized, checks all resources are available, and begins running its main loop until an exception is encountered or a resource becomes unavailable. If that happens, the block will be reassigned accordingly.