# CivInfra-Detection Model

## Civilian Infrastructure Detection from Satellite Imagery

A deep learning model for identifying civilian infrastructure in conflict zones using satellite and aerial imagery. This model supports humanitarian organizations, legal investigators, and human rights monitors in documenting and protecting civilian infrastructure.

## Model Overview

- **Architecture**: Deep Convolutional Neural Network (TensorFlow SavedModel)
- **Model Size**: 274 MB
- **Input**: RGB or multispectral satellite imagery
- **Output**: Multi-class classification (19 infrastructure categories)
- **Framework**: TensorFlow 2.x

## Performance Metrics

| Metric | Score |
|--------|-------|
| Training Accuracy | 95.53% |
| Validation Accuracy | 75.02% |
| Training Loss | 0.1376 |
| Validation Loss | 1.0840 |
| Inference Speed | Real-time capable |

## Detection Categories

The model identifies 19 types of civilian infrastructure:

1. **Hospitals** (9.3% of training data)
2. **Police Stations** (8.3%)
3. **Prisons** (7.7%)
4. **Airports** (7.2%)
5. **Dams** (6.5%)
6. **Water Treatment Facilities**
7. **Power Plants**
8. **Schools**
9. **Religious Buildings**
10. **Bridges**
11. **Roads**
12. **Residential Buildings**
13. **Commercial Buildings**
14. **Industrial Facilities**
15. **Agricultural Areas**
16. **Ports**
17. **Railway Stations**
18. **Communications Infrastructure**
19. **Emergency Services**

## Installation

### Prerequisites

```bash
pip install tensorflow>=2.15.0
pip install numpy pillow opencv-python
```

### Download Model

Due to the large model size (274 MB), the model files are stored using Git LFS.

```bash
git clone https://github.com/LemkinAI/CivInfra-Detection.git
cd CivInfra-Detection
```

## Usage

### Basic Usage

```python
import tensorflow as tf
import numpy as np
from PIL import Image

# Load the model
model = tf.saved_model.load('path/to/model')

# Load and preprocess image
image = Image.open('satellite_image.jpg')
image = image.resize((224, 224))  # Adjust size as needed
image_array = np.array(image) / 255.0
image_array = np.expand_dims(image_array, axis=0)

# Make prediction
predictions = model(image_array)
predicted_class = np.argmax(predictions, axis=1)

# Map to infrastructure type
infrastructure_types = [
    'Hospital', 'Police Station', 'Prison', 'Airport', 'Dam',
    'Water Treatment', 'Power Plant', 'School', 'Religious Building',
    'Bridge', 'Road', 'Residential', 'Commercial', 'Industrial',
    'Agricultural', 'Port', 'Railway', 'Communications', 'Emergency Services'
]

print(f"Detected: {infrastructure_types[predicted_class[0]]}")
```

### Batch Processing

```python
import glob

def process_batch(image_folder):
    results = []
    for image_path in glob.glob(f"{image_folder}/*.jpg"):
        # Process each image
        result = detect_infrastructure(image_path)
        results.append(result)
    return results
```

## Model Files

```
model/
├── fingerprint.pb           # Model validation fingerprint
├── keras_metadata.pb        # Keras layer metadata (18 KB)
├── saved_model.pb           # Model graph definition (140 KB)
└── variables/
    ├── variables.data-00000-of-00001  # Model weights (274 MB)
    └── variables.index                 # Variable index (2 KB)
```

## Applications

### Humanitarian Use Cases
- **Conflict Monitoring**: Track damage to civilian infrastructure
- **Protection Planning**: Identify critical infrastructure requiring protection
- **Damage Assessment**: Evaluate infrastructure impact after conflicts
- **Resource Allocation**: Guide humanitarian aid distribution

### Legal & Human Rights
- **Evidence Documentation**: Document attacks on civilian objects
- **War Crimes Investigation**: Identify potential violations of international humanitarian law
- **Pattern Analysis**: Detect systematic targeting of civilian infrastructure
- **Court Proceedings**: Provide evidence for international criminal cases

### Research & Analysis
- **Urban Planning**: Analyze infrastructure distribution in conflict zones
- **Risk Assessment**: Identify vulnerable infrastructure
- **Trend Analysis**: Track infrastructure changes over time
- **Policy Development**: Inform protection strategies

## Ethical Considerations

This model is designed for humanitarian purposes and should be used in accordance with:
- International Humanitarian Law
- Human Rights principles
- Privacy and data protection regulations
- Ethical AI guidelines

**Important**: This model should not be used for:
- Military targeting
- Surveillance of civilian populations
- Activities that could harm civilians
- Violating privacy rights

## Limitations

- **Geographic Bias**: Model performance may vary by region
- **Resolution Dependency**: Requires minimum image resolution for accuracy
- **Temporal Limitations**: Trained on specific time period data
- **Weather Conditions**: Performance affected by cloud cover and lighting
- **Update Frequency**: Infrastructure changes may not be immediately reflected

## Contributing

We welcome contributions to improve the model. Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Citation

```bibtex
@model{civinfra_detection_2024,
  title={CivInfra-Detection: Civilian Infrastructure Detection Model},
  author={Lemkin AI},
  year={2024},
  publisher={GitHub},
  url={https://github.com/LemkinAI/CivInfra-Detection}
}
```

## License

This model is released under the MIT License. See [LICENSE](LICENSE) for details.

## Support

- **Issues**: Report bugs via [GitHub Issues](https://github.com/LemkinAI/CivInfra-Detection/issues)
- **Discussions**: Join our [GitHub Discussions](https://github.com/LemkinAI/CivInfra-Detection/discussions)
- **Email**: models@lemkinai.org

## Acknowledgments

This model was developed to support humanitarian organizations and human rights investigators working to protect civilian infrastructure in conflict zones.

---
*Lemkin AI - Technology for Justice*