# LDTPLibrary User Guide
## 1. Usage

    *** Settings ***
    Library    LDTPLibrary
    
    *** Test Cases ***
    TestDemo
        Launch APP    gedit
        Close Window    *-gedit