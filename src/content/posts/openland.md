---
title: Ue5 雪地场景交互
published: 2026-05-10
pinne: true
description: 关于UE雪地场景的交互系统。
tags: [Ue, OpenLand]
category: UE
draft: false
image: ./images/满穗.png
---

## openland的ue项目


> [!TIP] opend项目下载地址
> https://github.com/SarletSKY/unreal-openland

![OpenLand项目](./images/Ue/openland/openland.png)

- 下载之后，关键是OpenLand的文件夹。它是一个Ue的工程项目。
- 将该OpenLand工程下的Content的所有文件copy到自己的ue工程项目。


## OpenLand的使用

该工程分为三个模式：**第一人称模式、ai群集模式、手k模式**

### 一、简单使用(假位移)[以第三人称模式演示]

1.  在/OpenLand/Blueprints/Deform下的**OpenLand_DeformManager**蓝图文件丢到场景下
2.  修改自己工程下Landscape的材质；选择到母材质。
![OpenLand工程材质示例图](./images/Ue/openland/openland2.png)
3.  材质修改如下图。
![OpenLand工程材质修改示例](./images/Ue/openland/openland3.png)
> 解释：将材质的最终输出结果先break分解，再加入该openland_deform_data材质函数解析，最后make连回材质属性。
4. 对Landscape细节下的动态材质打开
![Landscape的细节修改](./images/Ue/openland/openland4.png)
5. 确保**OpenLand_DeformManager**细节下的Follow Player Character必须打开
![OpenLand_DeformManager的细节](./images/Ue/openland/openland5.png)

### 二、脚印式交互(假位移)[以第三人称模式演示]
1.   同第一个方式的前四步一致
2.   **OpenLand_DeformManager**细节下的**Follow Player Character**关闭
3.   创建actor蓝图类(推荐使用ue第三人称的蓝图，创建子类)，并设置自己需要的人物骨骼网格体。【无需写任何蓝图功能】
4.   在该蓝图的组件下添加**OpenLand_DeformComponent**组件
![OpenLand_DeformComponent组件](./images/Ue/openland/openland6.png)
5.   并将该组件附加在骨骼网格体下，搭建两个该组件，一个左脚，一个右脚，可以设置在如果的骨骼插槽下。也可也设置脚印的大小和跟地面交互的高度。
![OpenLand_DeformComponent完整配置图](./images/Ue/openland/openland7.png)

### 三、虚拟高度网格(真实位移)[以第三人称模式演示]
1.   首先将ue工程项目设置的启用虚拟纹理支持给**打开**
![Ue项目设置](./images/Ue/openland/openland8.png)
2.   打开插件，将**Editor Scripting Utilities**的插件打开，确保能使用蓝图脚本；并下载**virtual  heightfield mesh**插件
![](./images/Ue/openland/openland9.png)
![Ue插件设置](./images/Ue/openland/openland10.png)
3.  执行**OpenLand_RVT_Widget**编辑控件工具,之后点击Add RVT Support,在场景自动生成**RVT_Volume_Height**和**RVT_Volume_Material**。
![OpenLand_RVT_Widget](./images/Ue/openland/openland11.png)
4.  对**RVT_Volume_Height**和**RVT_Volume_Material**进行配置虚拟纹理
![RVT_Volume_Height](./images/Ue/openland/openland12.png)
![RVT_Volume_Material](./images/Ue/openland/openland13.png)
5.  对Landscape材质修改成虚拟高度的材质模式
![Landscape材质修改](./images/Ue/openland/openland14.png)
6.  正常第5步操作完在landscape的细节里，**在虚拟纹理中绘制**会加入两个。如下图。
![landscape虚拟纹理](./images/Ue/openland/openland15.png)
7.  执行**OpenLand_HF_Mesh_Widget**编辑控件工具,之后点击Add HF Mesh Support,在场景自动生成**Virtual_HF_Mesh**
![OpenLand_HF_Mesh_Widget](./images/Ue/openland/openland16.png)
8.  将生成的Virtual_HF_Mesh，细节添加前面生成的RVT_Volume_Height。
![Virtual_HF_Mesh细节配置](./images/Ue/openland/openland17.png)
9.  再次点击Landscape，将细节中的**在主通道中绘制**改成**从不Never**
![Virtual_HF_Mesh细节配置](./images/Ue/openland/openland18.png)
10. 如果希望脚陷入到地形里的话，调整**height**的数值陷入的深度。需要改下材质如下图：
![landscape材质修改](./images/Ue/openland/openland19.png)
![效果](./images/Ue/openland/openland20.png)
11. 如果还要增加landscape和人物脚之间的偏移值，可以添加一个变量去调整
![增加高度偏移](./images/Ue/openland/openland21.png)

## Ai群集脚印交互

> 只需修改
