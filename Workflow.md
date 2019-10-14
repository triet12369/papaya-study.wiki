**Workflow**

![Object hierarchy](https://github.com/rii-mango/Papaya/raw/master/docs/images/uml.png)

--------------------------------------

Papaya instance control: `/main.js`

Constants: `/constant.js`

--------------------------------------
- `/core`: 
    - `/coordinate.js`:
    - `/point.js`:
- `/example`: contains example data, including images, surface, atlas
- `/surface`:
- `/ui`:
- `/utilities`:
- `/viewer`:
- `/volumes`:

--------------------------------------
# [Load images](https://github.com/triet12369/papaya-study/wiki/Workflow---Load-Images)

--------------------------------------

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
