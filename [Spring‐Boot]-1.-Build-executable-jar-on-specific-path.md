## 1. build.gradle  
**Add below example code lines in build.gradle**  
  
tasks.named('bootJar') {  
    archiveFileName = 'Error-Scarper-0.0.1.jar'  
    destinationDirectory = file("./")  
}  

## 2. Use Java for gradle extenstion
**Project > build > bootjar > Run task**  
  
![image](https://github.com/BoxerChoi/Error-Scraper/assets/50482015/3b573791-7bce-444b-a4a8-96f94e086b9e)
