## 1. SDF SW Tracing 设计

Light probe grid 做 global df tracing， 场景做  Map Manager 分块，每个分块分别做voxelize， 交点通过场景 voxel 3d texture拿到颜色, 获取一次bounce 间接光照


### 主要有以下4个步骤：
1）global df 生成 https://www.cnblogs.com/Gr-blogs/p/18027749  --》 生成相机范围内的clipmap 

2）voxel 生成  ->分区voxel， 所有area都做voxelize

3) probe 做tracing: TODO:: sdf覆盖 范围内的voxel 和 volume grid都要做更新， 根据sdf trace到对应的体素后，采集 base color ,camera九宫格范围

`for(auto volume: all scene volumes)`
`{`
`找到当前 area的voxel，相机范围内的gdf`

`volume内的probe 做trace---》 irradiance 和distance`
`和上一帧的irradiance 做融合`
`// todo:边界衰减处理`
`}`

4）probe 采集 
--》切比雪夫加三线性插值，采集 附近的8个probe, 生成sreen space irradiance 贴图



<img width="841" height="814" alt="image" src="https://github.com/user-attachments/assets/cbc8b2f0-e157-4bc2-a8c2-025f979279dd" />

