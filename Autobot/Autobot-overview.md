# Autobot

Objectives - to increase crash-free, to identify functional and drawing regressions.  
The idea is to take a couple of thousand real user scores and perform a series of operations on each file (changing the presentation type, transposing, deleting measures, etc.). Make sure everything works as expected.  
And also creating a tool for controlling the change in drawing, that is, for each file, save the drawing data, modify the implementation, and compare the current drawing data with the previously saved ones (similar to vtests, but with more control and information about changes, with the possibility of filtering)


## Using
To use Autobot, you need to set two environment variables: 

* `MU_AUTOBOT_FILES_PATH` - path to score files 
* `MU_AUTOBOT_DATA_PATH` -  path to autobot data (drawdata, reports and etc)

MuseScore must be built with autobot module (`BUILD_AUTOBOT_MODULE=ON`)  
  
To open autobot panel, go to `DevTools -> Autobot -> Open Autobot`.    
Autobot panel have a test case selector and list of files for testing (loaded from MY AUTOBOT FILES PATH).  
We can select a test case (for example Zoom) and run it for all files or one file.
   
The result of the test performed we can see on the Autobot panel and in a test report, which will created in `MU_AUTOBOT_DATA_PATH/reports` dir.   
   
Report example: `reports/Zoom_202103251702.txt`
```
Test: Zoom
date: 2021.03.25 17:02
steps: LoadScore Zoom_100 Zoom_50 Zoom_100 CloseScore 

File: staff-3.mscx
  begin step: LoadScore
  end: success
  begin step: Zoom_100
    view zoom: 100
  end: success
  begin step: Zoom_50
    view zoom: 50
  end: success
  begin step: Zoom_100
    view zoom: 100
  end: success
  begin step: CloseScore
  end: success
end file: success
===============================================
...
```


## Adding new test case (development)
Each test case consists of test steps, so to add a new test case, one needs to add its name and steps, which will perform, for example Zoom test case:   
```cpp
Autobot::Autobot()
{
    ...
    m_testCases = {
        makeTypicalTC("Zoom", {
            new AbScoreLoadStep(),
            new AbScoreZoom(100),
            new AbScoreZoom(50, ITestStep::Delay::Long),
            new AbScoreZoom(100, ITestStep::Delay::Long),
            new AbScoreCloseStep(ITestStep::Delay::Long)
        }),
```

Test steps must implement `ITestStep` interface
```cpp
class ITestStep
{
public:
    virtual ~ITestStep() = default;

    enum class Delay {
        Fast,
        Normal,
        Long
    };

    virtual std::string name() const = 0;
    virtual Delay delay() const = 0;
    virtual void make(const IAbContextPtr& ctx) = 0;
    virtual async::Channel<IAbContextPtr> finished() const = 0;
};
```

* name - step name
* delay - delay for step perform (needs for visual step, to see the result)
* make - method with step implementation 
* finished - channel for notification about finished
    
Conveniently use `AbBaseStep` class for steps implementation.       

On input test step giving `Context`, which contains common data, for example, file path, and some data from previous steps. Each step may set in the context some data, which may be used in the next steps, for debugging and for creating a report. In the report writing all data from context. As needs, we can add new data (new keys) for context (Do not forget to add it for report writing, see `AbReport`).  
   
See current steps implementation as example.  
