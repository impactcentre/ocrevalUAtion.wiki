Once you have [installed](https://github.com/impactcentre/ocrevalUAtion/wiki/How-to-install-ocrevalUAtion) a version of ocrevalUAtion-X.Y.Z-jar-with-dependencies, you can run it as follows:

    java -jar ocrevalUAtion-X.Y.Z-jar-with-dependencies.jar -gt {ground_truth_file} [encoding] -ocr {ocr_file} [encoding] -d {output_directory} [-r replacements_file] 

Where:

* **{ground_truth_file}** = the full path to a ground truth file. Supported formats: Text, PAGE.
    
* **{ocr_file}** = the full path to an OCR result file. Supported formats: Text, PAGE, hOCR, FineReader xml.
    
* **[encoding]** = the file encoding type (optional).
    
* **[-r replacements_file]** = a text file with replacements patterns for special characters (optional).

Example:

    java -jar ocrevalUAtion-0.9.2-jar-with-dependencies.jar -gt groundtruth.xml utf8 -ocr ocr.txt utf8 -d output -r replacements.txt
     
      
     
