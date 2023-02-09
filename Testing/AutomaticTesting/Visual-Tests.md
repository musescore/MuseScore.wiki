# Visual Tests
   
The main idea is to compare the current draw data with the reference data.  
   
## Work with CI  
  
When a pull request is made, a visual test (vtest) is run on CI. The test generates the current draw data and compares it with reference data. If a difference is found, the test will fail. The archive of the test artifact will contain files in which the difference is found, and html report.   

If the changes are expected (for example, you have explicitly changed the position of the element), then you need to update the reference data. To do this, you need to run the script `bash vtest/gen-ref-data.sh`, from the repository root, and the musescore must be assembled and installed to the path `build.debug/install/bin/mscore` (otherwise, specify the path to the musescore after the argument `-m`). If you are developing on Windows, use GitBash.    
Commite updated reference data.   




 