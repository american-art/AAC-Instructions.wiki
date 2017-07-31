Mapping rules are used to mapping classification terms to AAT terms & URLs.

The repository can be found from https://github.com/american-art/AAT-Term-Mappings, which includes all raw data of mappings.

In order to use these mappings in Karma, data needs to be cleaned first. 
In https://github.com/american-art/AAT-Term-Mappings/tree/master/karma, `cleaned_data` folder contains all cleaned data. The detailed file format can be found in repo's [readme file](https://github.com/american-art/AAT-Term-Mappings/blob/master/karma/readme.md). 
Once all data are prepared, run `python generate_pylib.py` to get a output file named `aat_term.py` which can be used by Karma. Copy this file to `$KARMA_HOME/python` and restart Karma.

After that, use `AATTerm.get_aat_uri(museum, classification_term)` or `AATTerm.get_aat_term(museum, classification_term)` in [PyTransform](https://github.com/usc-isi-i2/Web-Karma/wiki/Transforming-Data#transformations-using-python) of Karma. 
Here's an example of PyTransform: `return AATTerm.get_aat_term("gm", getValue("Classification"))`, in which the first argument `gm` is the museum prefix and the second argument is the value of column `Classification`.