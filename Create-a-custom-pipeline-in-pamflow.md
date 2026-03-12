Adding a new pipeline in pamflow is simple by using the Kedro CLI tools. Here is the straightforward, step-by-step process:

### 1. Generate the Pipeline

Open your terminal in the root of your Kedro project and run the following command:

```bash
kedro pipeline create [pipeline_name]

```

*(Replace `[pipeline_name]` with your desired name, e.g., `data_science` or `preprocessing`.)*

**What this does:**

* Creates a folder in `src/[your_project]/pipelines/[pipeline_name]`.
* Generates template files: `nodes.py` (for your logic) and `pipeline.py` (for the structure).
* Creates a configuration folder in `conf/base/pipelines/[pipeline_name]`.

---

### 2. Define your Logic in `nodes.py`

Open `src/[your_project]/pipelines/[pipeline_name]/nodes.py` and write your Python functions.

```python
def my_first_node(data):
    # Your transformation logic here
    return data.upper()

```

---

### 3. Connect the Nodes in `pipeline.py`

Open `src/[your_project]/pipelines/[pipeline_name]/pipeline.py`. Use the `node()` function to map your Python functions to inputs and outputs defined in your **Data Catalog**.

```python
from kedro.pipeline import Pipeline, node
from .nodes import my_first_node

def create_pipeline(**kwargs):
    return Pipeline([
        node(
            func=my_first_node,
            inputs="raw_data_from_catalog",
            outputs="processed_data_output",
            name="transform_node",
        ),
    ])

```

---

### 4. Register the Pipeline (Auto-Discovery)

In modern Kedro versions (0.18.x+), pipelines are often auto-discovered. Check your `src/[your_project]/pipeline_registry.py` to ensure it is being picked up. You should see a section that looks like this:

```python
def register_pipelines() -> dict[str, Pipeline]:
    pipelines = find_pipelines()
    pipelines["__default__"] = sum(pipelines.values())
    return pipelines

```

---

### 5. Verify and Run

To make sure Kedro sees your new pipeline, list them first:

```bash
kedro registry list

```

Then, run only your new pipeline to test it:

```bash
kedro run --pipeline=[pipeline_name]

```

---

### Troubleshooting Tip: Check your Nodes

If the run fails, you can use the command we discussed earlier to see exactly how Kedro is interpreting your new pipeline's structure:

```bash
kedro pipeline describe [pipeline_name]

```

**Would you like me to help you write the specific code for one of your nodes or help you register a dataset in the `catalog.yml` for this new pipeline?**