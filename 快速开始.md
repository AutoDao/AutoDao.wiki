#### 快速开始

##### 注解
```java
@Table(name = "user")
@Index(name = "id_card_vision_index", columns = {"idCard", "vision"}, unique = true)
public class User extends Model{

    @Column(name = "userName", notNULL = true)
    public String name;

    @Column(notNULL = true, defaultValue = "89900", check = "idCard>0", unique = false)
    public int idCard;
    public float vision;
    public long registTime;
    public boolean logined;
    public byte[] avatar;

    @Column(name = "addressName")
    @Mapping(name = "name")
    public List<Address> addresses;

    @Column(name = "photoId")
    public Photo photo;

    @Serializer(
            serializerCanonicalName = "com.example.autodao.DateSerializer",
            serializedTypeCanonicalName = "long"
    )
    public Date createTime;

}
```

##### 生成代码
对实体类定义了注解后，需要生成相关的代码（DAO，Contract），直接使用Gradle命令行工具
```xml
./gradlew clean assembleDebug /** MAC平台 */
```
##### CRUD
###### 插入
```java
new Insert(injector).from(User.class).with(user).insert();
```

###### 删除
```java
new Delete(injector).from(User.class).where(UserContract.USERNAME_COLUMN+"=?", "xx").delete();
```

###### 修改
```java
new Update(injector, UserContract.USERNAME_COLUMN, UserContract.VISION_COLUMN, UserContract.IDCARD_COLUMN, UserContract.CREATETIME_COLUMN)
                .from(User.class)
                .where(UserContract.IDCARD_COLUMN+"=?", 1111)
                .with(user)
                .update();
```

###### 查询
```java
List<User> users = new Select(injector)
                .from(User.class)
                .where(UserContract.USERNAME_COLUMN + "=?", "tubb")
                .or(UserContract.IDCARD_COLUMN+"=?", 19120)
                .select();

User userObj = new Select(injector, UserContract._ID_COLUMN, UserContract.USERNAME_COLUMN, UserContract.IDCARD_COLUMN)
                .from(User.class)
                .where(UserContract.USERNAME_COLUMN + "=?", "tubb")
                .selectSingle();
```

###### Join Select
```java
Object obj = new JoinSelect(injector, "u._id uid", "u.userName userName", "a.name addressName")
                .from(User.class, "u")
                .innerJoin(Address.class, "a")
                .on("u._id=a._id")
                .select(new JoinSelect.CursorHandler() {
                    @Override
                    public Object onHandle(Cursor cursor) {
                        List<UserAddress> userAddresses = new ArrayList<>(cursor.getCount());
                        while (cursor.moveToNext()) {
                            UserAddress userAddress = new UserAddress();
                            long userId = cursor.getLong(cursor.getColumnIndex("uid"));
                            String userName = cursor.getString(cursor.getColumnIndex("userName"));
                            String addressName = cursor.getString(cursor.getColumnIndex("addressName"));
                            userAddress.userId = userId;
                            userAddress.userName = userName;
                            userAddress.addressName = addressName;
                            userAddresses.add(userAddress);
                        }
                        cursor.close();
                        return userAddresses;
                    }
                });
List<UserAddress> userAddressList = (List<UserAddress>) obj;
```