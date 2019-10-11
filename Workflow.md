Workflow

**1. init Papaya instance**

**Summary**
- Catch onLoad event
- Build containers
**Details**
- OnLoad: call `papaya.Container.startPapaya`
- startPapaya(): 
    - window.scrollTo(0, 0);
    - set Container.DICOM_SUPPORT flag
    - call `papaya.Container.buildAllContainers()`
- buildAllContainers():
