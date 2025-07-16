## 1. SDF SW Tracing 设计

Light probe grid 做 global df tracing， 场景做  Map Manager 分块，每个分块分别做voxelize， 交点通过场景 voxel 3d texture拿到颜色, 获取一次bounce 间接光照


## 2. 实现步骤
1）global df 生成

通过Object culling 生成相机范围内的3层clipmap 

2）voxel 生成 

分区voxel， 所有area都做voxelize

3) probe 做tracing

sdf覆盖 范围内的voxel 和 volume grid都要做更新， 根据sdf trace到对应的体素后，采集 base color ,camera九宫格范围

```
for(auto volume: all scene volumes)
{
找到当前 area的voxel，相机范围内的gdf

volume内的probe 做trace---》 irradiance 和distance
和上一帧的irradiance 做融合
// todo:边界衰减处理
}
```

4）probe 采集 
--》切比雪夫加三线性插值，采集 附近的8个probe, 生成sreen space irradiance 贴图


<img width="831" height="806" alt="image" src="https://github.com/user-attachments/assets/7886ee81-0e21-4aec-af4c-cdc5f6d551d7" />

Probe Grid Irradiance
<img width="929" height="328" alt="image" src="https://github.com/user-attachments/assets/7c8c29aa-122a-49dd-8b4c-d9b318d033d8" />

Probe Grid Distance
<img width="924" height="327" alt="image" src="https://github.com/user-attachments/assets/226fa66f-c8dd-4a50-ae4a-830f40434117" />

IndirectLight:
<img width="690" height="682" alt="image" src="https://github.com/user-attachments/assets/60ca4e85-8175-46ad-991e-7794b99cadfc" />

