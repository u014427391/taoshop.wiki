
【mybatis Exception】

Invalid bound statement (not found)：
①Mapepr.xml文件中文nameapce没有和mapper接口发生映射
②有可能是在IDEA编辑器运行的项目，需要project structure设置mybatis的xml文件夹为resource


获取后台timestamp类型数据，页面得到一串unix long类型数据，解决方案是用fastjson的@JSONField注解可以解决
```
 @JSONField(format ="yyyy-MM-dd HH:mm:ss")
 private Date createTime;
```

【SpringBoot扫描问题】 
mybatis默认typeAliasesPackage是不支持正则扫描package的，项目扫描不到用通配符表示的包路径com.muses.taoshop.*.entity，
解决方案是typeAliasesPackage正则扫描package中的bean
解决方案来自csdn博客[链接](https://blog.csdn.net/zjcjava/article/details/71403319)

```
 public static String setTypeAliasesPackage(String typeAliasesPackage) {
        ResourcePatternResolver resolver = (ResourcePatternResolver) new PathMatchingResourcePatternResolver();
        MetadataReaderFactory metadataReaderFactory = new CachingMetadataReaderFactory(
                resolver);
        typeAliasesPackage = ResourcePatternResolver.CLASSPATH_ALL_URL_PREFIX
                + ClassUtils.convertClassNameToResourcePath(typeAliasesPackage)
                + "/" + DEFAULT_RESOURCE_PATTERN;
        try {
            List<String> result = new ArrayList<String>();
            Resource[] resources = resolver.getResources(typeAliasesPackage);
            if (resources != null && resources.length > 0) {
                MetadataReader metadataReader = null;
                for (Resource resource : resources) {
                    if (resource.isReadable()) {
                        metadataReader = metadataReaderFactory
                                .getMetadataReader(resource);
                        try {
                            // System.out.println(Class.forName(metadataReader.getClassMetadata().getClassName()).getPackage().getName());
                            result.add(Class
                                    .forName(
                                            metadataReader.getClassMetadata()
                                                    .getClassName())
                                    .getPackage().getName());
                        } catch (ClassNotFoundException e) {
                            e.printStackTrace();
                        }
                    }
                }
            }
            if (result.size() > 0) {
                HashSet<String> h = new HashSet<String>(result);
                result.clear();
                result.addAll(h);
                typeAliasesPackage=String.join(",",(String[]) result.toArray(new String[0]));
                System.out.println(typeAliasesPackage);
            } else {
                throw new RuntimeException(
                        "mybatis typeAliasesPackage 路径扫描错误,参数typeAliasesPackage:"
                                + typeAliasesPackage + "未找到任何包");
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        return typeAliasesPackage;
    }
```




参考资料:

[电商数据库设计](https://hacpai.com/article/1515423943808?p=1&m=0)

[购物商城数据库设计-商品表设计](https://my.oschina.net/u/3658366/blog/1820965)

[数据库学习笔记](https://www.kancloud.cn/hx78/sql/320532)

[Sku 多维属性状态判断算法](https://keelii.github.io/2016/12/22/sku-multi-dimensional-attributes-state-algorithm/)