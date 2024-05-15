Cktools系列子包的引用合集，并且一些不好分类的工具类也放在这个类库

## 特性（Attribute）

|名称|作用|
|-----|--|
|EnumDescriptionAttribute| 可配置更多属性，用于`DescriptionAttribute`不能满足时|
|GuidAttribute| 标记属性必须是GUID，继承官方的`GuidAttribute`|
|JsonStringAttribute| 标记属性或字段为json格式的字符串,继承官方的`RequiredAttribute`|
|NotEmptyAttribute| 标记属性或字段为必填且不能为空数组,继承官方的`RequiredAttribute`|
