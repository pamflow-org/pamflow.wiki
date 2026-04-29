pamflow provides an extensible framework for users to define and compute custom acoustic indices beyond the built-in suite. This section describes how to implement your own acoustic indices.

## Step 1: Create a Custom Indices Class

Create a new Python file in your project (e.g., `my_custom_indices.py`):

```
from pamflow.pipelines.acoustic_indices.utils import AcousticIndices

class MyCustomIndices(AcousticIndices):
    """Custom acoustic indices for specialized analysis."""
    
    def compute_CUSTOM_BIOPHONY(self, params):
        """
        Compute custom biophonic index.
        
        Parameters
        ----------
        params : dict
            Configuration dict with keys like 'band_lower', 'band_upper'
        
        Returns
        -------
        float
            Computed index value
        """
        import numpy as np
        band_lower = params.get('band_lower', 2000)
        band_upper = params.get('band_upper', 12000)
        
        # Get frequency indices
        mask = (self.fn >= band_lower) & (self.fn <= band_upper)
        
        # Compute your metric
        energy = np.sum(self.Sxx_power[:, mask], axis=1).mean()
        return energy
```

## Step 2: Add Parameters to Configuration

Edit `conf/parameters/acoustic_indices.yml`:

```
indices_settings:
  ACI:
  ADI:
    fmin: 0
    fmax: 24000
    bin_step: 1000
    index: shannon
    dB_threshold: -40
  # ... other built-in indices ...
  
  CUSTOM_BIOPHONY:
    band_lower: 2000
    band_upper: 12000
```

## Step 3: Register Custom Indices in the Pipeline
Edit `utils.py` to import and use your custom class in the `compute_acoustic_indices_single_file` function:

```
from my_custom_indices import MyCustomIndices  # Add this import

def compute_acoustic_indices_single_file(
    path_audio,
    params_preprocess=None,
    params_indices=None,
    verbose=True,
):
    # ... existing code ...
    
    # Use custom indices class instead of AcousticIndices
    indices_computer = MyCustomIndices(s, Sxx, tn, fn, params_indices)
    df_indices_file = indices_computer.compute_selected_indices()
    
    return df_indices_file
```

## Example: Simple Custom Index

```
def compute_PEAK_FREQUENCY(self, params):
    """Mean frequency of spectral peaks per time window."""
    import numpy as np
    
    # Get max frequency in each time window
    peak_freqs = self.fn[np.argmax(self.Sxx, axis=0)]
    return np.mean(peak_freqs)
```

## Testing Your Custom Index

Before running the full pipeline, test locally:

```
from pamflow.pipelines.acoustic_indices.utils import preprocess_audio_file
from my_custom_indices import MyCustomIndices

# Load and preprocess sample audio
s, Sxx, tn, fn = preprocess_audio_file(
    "path/to/audio.wav", 
    params_preprocess
)

# Instantiate and compute
indices = MyCustomIndices(s, Sxx, tn, fn, params_indices)
result = indices.compute_selected_indices()
print(result)
```
