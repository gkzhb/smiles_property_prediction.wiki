## Dependencies

* pytorch
* mol2vec
  * rdkit
* pysmiles
* dgl
* imbalanced-learn

```bash
conda install pytorch torchvision cudatoolkit=10.2 -c pytorch
pip install git+https://github.com/samoturk/mol2vec
conda install -c rdkit rdkit
pip install pysmiles
conda install -c dglteam dgl
conda install -c conda-forge imbalanced-learn 
```

## Reading SMILES String

* [Chem module — ChemML documentation](https://hachmannlab.github.io/chemml/chemml.chem.html)
* [pysmiles · PyPI](https://pypi.org/project/pysmiles/)
* [SMILES Line Notation — Toolkits -- Python](https://docs.eyesopen.com/toolkits/python/oechemtk/SMILES.html)
* [Chemistry Programming with Python - Convert a SMILE String to InChI Using ChemSpider (Tutorial) - InChI Trust](https://www.inchi-trust.org/inchi-post/chemistry-programming-with-python-convert-a-smile-string-to-inchi-using-chemspider-tutorial/)

## Model

* [Levenshtein Augmentation Improves Performance of SMILES Based Deep-Learning Synthesis Prediction](https://chemrxiv.org/articles/preprint/Levenshtein_Augmentation_Improves_Performance_of_SMILES_Based_Deep-Learning_Synthesis_Prediction/12562121)
* [GitHub - samoturk/mol2vec: Mol2vec](https://github.com/samoturk/mol2vec)
  * Pre-Trained Model: 
    * [model_300dim.pkl](https://github.com/samoturk/mol2vec/blob/master/examples/models/model_300dim.pkl)
    * We are now using [the old one](https://github.com/samoturk/mol2vec/blob/d9cb3cc3ccbab01a5265b9da41ece079199cc8e2/examples/models/model_300dim.pkl) which is 100 dim
  * Tutorials:
    * [mol2vec/examples at master · samoturk/mol2vec · GitHub](https://github.com/samoturk/mol2vec/tree/master/examples)
    * [mol2vec_notebooks/Notebooks at master · samoturk/mol2vec_notebooks · GitHub](https://github.com/samoturk/mol2vec_notebooks/tree/master/Notebooks)
  * Documentations: [Mol2vec documentation — mol2vec 0.1 documentation](https://mol2vec.readthedocs.io/en/latest/)

## Problems

* [imblearn - 'RandomOverSampler' object has no attribute '_validate_data' - Stack Overflow](https://stackoverflow.com/questions/62375457/randomoversampler-object-has-no-attribute-validate-data)
  * minimum sklearn version is 0.23.0: `conda install scikit-learn=0.23.0`
  * But I failed to install the above sklearn