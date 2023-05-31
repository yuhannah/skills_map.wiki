# CMake 依赖可视化工具
## CMake Graphviz
```
sudo apt-get install graphviz
```

```
# 项目最高CMakeLists.txt目录
cd build/
cmake .. --graphviz=<filename>.dot
# 转换成图片
dot <filename>.dot -T png -o <figurefilename>.png
```