sonar-scanner 报  java.lang.OutOfMemoryError：GC overhead limit exceeded  错误

解决办法：
设置环境变量
```
SONAR_SCANNER_OPTS="-XX:-UseGCOverheadLimit -Xmx1024m" sonar-scanner
```


引用：
- http://www.cnblogs.com/hucn/p/3572384.html
- http://stackoverflow.com/questions/12967427/sonar-outofmemoryerror-java-heap-space