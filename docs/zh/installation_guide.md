# 安装指南<a name="ZH-CN_TOPIC_0000002552472695"></a>

本文档介绍Ucache智能读缓存的安装方法，涵盖环境要求与编译安装读缓存库的操作步骤，适用于在鲲鹏服务器和openEuler操作系统上安装Ucache的用户。

## 特性描述<a name="ZH-CN_TOPIC_0000002551640122"></a>

Ucache智能读缓存通过I/O智能预取精准识别热点请求，并针对顺序、间隔等I/O流进行I/O预取，将I/O提前载入读缓存。通过LRU算法淘汰冷数据，Ucache读缓存能够提高缓存的I/O命中率，提升读性能。

## 环境要求<a name="ZH-CN_TOPIC_0000002551640121"></a>

本文基于鲲鹏服务器和openEuler操作系统提供指导，在正式操作前请确保软硬件均满足要求。

**硬件要求<a name="zh-cn_topic_0000001217080138_section10273165810425"></a>**

| 项目    | 描述         |
|-------|------------|
| CPU型号 | 华为鲲鹏920处理器 |

**软件要求<a name="section1240364411598"></a>**

| 项目     | 描述                      |
|--------|-------------------------|
| 操作系统   | <ul><li>openEuler 20.03 LTS SP1</li><li>openEuler 22.03 LTS SP1</li></ul> |
| Ucache | 1.0.0                   |

>![](public_sys-resources/icon-note.gif) **说明：** 
>Ucache基于开源ocf进行开发，可以在[ocf仓库（dev-UCache分支）](https://gitcode.com/boostkit/ocf/tree/dev-UCache)获取源码。
>
## 编译安装读缓存库<a name="ZH-CN_TOPIC_0000002520640142"></a>

1. 下载ocf仓库代码，使用Ucache补丁，并打包。

    ```sh
    cd /home
    git clone https://github.com/Open-CAS/ocf.git
    cd ocf
    git checkout d1d6d7cb5f55b616d2aa5123f84ce4ece10fdb0b
    git clone https://gitcode.com/boostkit/ocf.git ocf_patch
    git apply ocf_patch/ucache.patch --check
    git apply ocf_patch/ucache.patch
    cd ..
    tar -zcvf lava-ocf-adaptor-1.0.0.tar.gz ocf/
    ```

2. 进入`/home`目录，重新生成RPMbuild目录。

   环境需要先安装rpmbuild工具及依赖：

     ```sh
     yum install rpm-build rpmdevtools zlib-devel
     ```

   1. 修改`.rpmmacros`文件。

        ```sh
        vi /root/.rpmmacros
        ```

   2. 修改`%_topdir`的路径为`/home/rpmbuild`。若文件不存在，则新增一行保存退出。

        ![修改%_topdir的路径为/home/rpmbuild的操作界面截图](figures/zh-cn_image_0000002520640162.png)

   3. 执行rpmdev-setuptree初始化构建目录。

        ```sh
        rpmdev-setuptree
        ```

3. 修改rpmmacros文件，注释掉下面红框中的内容。

    ```sh
    vi /root/.rpmmacros
    ```

    ![修改rpmmacros文件的操作界面截图](figures/zh-cn_image_0000002520480174.png)

4. 将源码压缩包和spec文件拷贝到`/home/rpmbuild`子目录中。

    ```sh
    cp /home/lava-ocf-adaptor-1.0.0.tar.gz /home/rpmbuild/SOURCES
    cp /home/ocf/lava-ocf-adaptor.spec /home/rpmbuild/SPECS
    ```

5. 编译rpm包。

    默认出包命令：

    ```sh
    rpmbuild -bb /home/rpmbuild/SPECS/lava-ocf-adaptor.spec
    ```

    编译完成会生成如下rpm包。

    ![编译rpmbuild完成后生成的lava-ocf-adaptor rpm包文件列表截图](figures/zh-cn_image_0000002520640158.png)

6. 安装rpm包，以aarch64为例。

    ```sh
    cd /home/rpmbuild/RPMS/aarch64/
    rpm -ivh lava-ocf-adaptor-1.0.0-1.aarch64.rpm
    ```

    安装后，lava-ocf-adaptor-1.0.0-1.aarch64.rpm文件如下：

    ![执行rpm -ivh安装lava-ocf-adaptor rpm包后的安装回显与已安装文件列表截图](figures/zh-cn_image_0000002551520153.png)

    >![](public_sys-resources/icon-note.gif) **说明：** 
    >所有对外接口及接口说明在`ocf_adaptor.h`中，其他头文件定义一些结构体和错误码。
    >应用程序集成读缓存，编译时，增加链接选项`-llava_cache`即可。

## 修订记录

| 文档版本 | 发布日期  | 修改说明       |
| ------- | -------|----------|
| 01 | 2024-06-30 | 第一次正式发布。 |
