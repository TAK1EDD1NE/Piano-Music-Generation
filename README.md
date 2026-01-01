# Piano Music Generation

This project implements a piano music generation system using machine learning, specifically designed for classical music datasets like Mozart.

## Features

- MIDI data extraction and preprocessing
- LSTM with attention mechanism for music generation
- 4-entity modeling (Pitch, Duration, Velocity, Octave)
- Support for classical music archives

## Setup Instructions

1. **Upload to Google Drive**:
   - Create a folder named `fds-project` in your Google Drive root.
   - Upload all the contents of this repository into the `fds-project` folder.

2. **Open in Google Colab**:
   - Go to [Google Colab](https://colab.research.google.com/).
   - Upload the `piano-music-generation.ipynb` notebook.
   - Or open it directly if you have it linked.

3. **Runtime Configuration**:
   - In Colab, go to Runtime > Change runtime type.
   - Select "T4 GPU" as the hardware accelerator.
   - Ensure you have sufficient GPU quota.

4. **Run the Notebook**:
   - Follow the cells in order: installation, data loading, training, and generation.
   - The notebook is pre-configured for Mozart dataset but can be adapted.

## Project Structure

- `piano-music-generation.ipynb`: Main notebook with EDA, preprocessing, training, and generation
- `classical-music-archive/`: MIDI files organized by composer
- `processed_data_mozart/`: Preprocessed data (generated after running preprocessing)
- `vocabularies_mozart/`: Token vocabularies (generated after preprocessing)

## Requirements

- Python 3.7+
- pretty_midi
- mido
- torch
- numpy
- pandas
- matplotlib
- seaborn

## Usage

1. Run the EDA section to understand the data.
2. Execute preprocessing to prepare training data.
3. Train the model (may take time on GPU).
4. Generate new music samples.

## Contributing

Feel free to fork and contribute improvements!