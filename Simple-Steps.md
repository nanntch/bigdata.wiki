```java
1. start Compute Engine (hadoop-docker)

2. SSH -> Open in browser window
   >@hadoop-docker

3. Check Image -> sudo docker images
   >Image Name

4. Check Running image -> sudo docker ps
   >Container ID

5. Run image -> sudo docker run –hostname=<<image name>> ..
   >@quickstart
or
attach image -> sudo docker exec -it <<CONTAINER ID>> 
   >@quickstart

   >>> WORK <<<

6. Exit(kill) -> exit / 
   Exit(unkill) -> Ctrl-P + Ctrl-Q

7. Commit -> sudo docker commit <<CONTAINER ID>> cloudera/quickstart

8. Sudo docker kill <container id> //เพื่อรีค่าใหม่หมดเลย ถ้ามันerror

9. Sudo apt -get //update version sudo

10. Sudo docker rmi -f <image id> //ลบ image ที่ไม่ได้ใช้

11. sudo docker stop $(sudo docker ps  -a -q)    //stop ทั้งหมดที่ run อยู่
    
```

[สรุป 1](https://l.facebook.com/l.php?u=https%3A%2F%2Fdocs.google.com%2Fdocument%2Fd%2F1nvmt3_fCq4U5Q-5w6X8cLqGucxWADDCk6ulQIscWEhE&h=ATMXaSDFzYEi7UJYfAKn9LajfUoW6AlmjN4P03wlSlGFWklwKOdfKGRk3y5HyjdDaW0n8SX6fJYe-13IhfiodHl6jFdRRAy_hvVyYF1jsYnsUDvdQG9oOCkxeYvhok1hVYXEZkaoNDGXsQ)

[สรุป 2](https://l.facebook.com/l.php?u=https%3A%2F%2Fdocs.google.com%2Fdocument%2Fd%2F12nA8lnA7hM1q-eivrw0pdnJ4yae2px-qxoiMZgkOWgQ%2Fedit%3Fusp%3Dsharing&h=ATMXaSDFzYEi7UJYfAKn9LajfUoW6AlmjN4P03wlSlGFWklwKOdfKGRk3y5HyjdDaW0n8SX6fJYe-13IhfiodHl6jFdRRAy_hvVyYF1jsYnsUDvdQG9oOCkxeYvhok1hVYXEZkaoNDGXsQ)

