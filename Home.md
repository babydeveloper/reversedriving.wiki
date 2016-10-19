### Welcome to the ReverseDriving wiki!

####1. 주행상황
 1. toMiddle : 
 2. angle : 
 3. speed : 
 4. toStart : 
 5. dist_track : 
 6. dist_cars : 
 7. track_width : 
 8. track_dist_straigth : 
 9. track_curve_type : 
 10. track_dists : 
 11. track_angles : 
 12. damage : 
 13. damage_max : 
 14. total_car_num : 
 15. my_rank : 
 16. opponent_rank : 

####2. 명령
 1. steerCmd : 차 각도와 차량 및 차선 중앙선의 위치 등을 이용해 구하는 **차가 움직일 각도**.
              차선의 중심과 차량 위치간 차이를 최소로 하도록 목표하는 경우 아래와 같이 구할 수 있음.


```
steerCmd = C * (angle - dist_center / road_width)
```

 2. accelCmd : 
 3. brakeCmd : 
 4. forwardCmd : 