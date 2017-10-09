@Entity
@Table(name = "point")
public class PointDO extends BaseEntity implements Serializable {
    //主键id
    private Long id;
    //监控点编号
    private String num;
    //监控点名称
    private String name;
    //设备类型
    private int type;
    //经度
    private String longitude;
    //经度
    private String latitude;
    //通道编号
    private int chan;
    //设备编号
    private Long deviceId;
    //监控区域id
    private Long areaId;

    @Column(name = "num", columnDefinition = "NVARCHAR2(64)")
    public String getNum() {
        return num;
    }

    public void setNum(String num) {
        this.num = num;
    }

    @Column(name = "name", columnDefinition = "NVARCHAR2(64)")
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Column(name = "type", columnDefinition = "number(16)")
    public int getType() {
        return type;
    }

    public void setType(int type) {
        this.type = type;
    }

    @Column(name = "longitude", columnDefinition = "NVARCHAR2(64)")
    public String getLongitude() {
        return longitude;
    }

    public void setLongitude(String longitude) {
        this.longitude = longitude;
    }

    @Column(name = "latitude", columnDefinition = "NVARCHAR2(64)")
    public String getLatitude() {
        return latitude;
    }

    public void setLatitude(String latitude) {
        this.latitude = latitude;
    }

    @Column(name = "chan", columnDefinition = "number(2)")
    public int getChan() {
        return chan;
    }

    public void setChan(int chan) {
        this.chan = chan;
    }

    @Column(name = "device_id", columnDefinition = "number(16)")
    public Long getDeviceId() {
        return deviceId;
    }

    public void setDeviceId(Long deviceId) {
        this.deviceId = deviceId;
    }

    @Column(name = "area_id", columnDefinition = "number(16)")
    public Long getAreaId() {
        return areaId;
    }

    public void setAreaId(Long areaId) {
        this.areaId = areaId;
    }

    @Id
    @Column(name = "id", columnDefinition = "number(16)")
    @SequenceGenerator(name = "generator_device_check", sequenceName = "device_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.AUTO,  generator = "generator_device_check")
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public PointDO() {}

    public PointDO( String num, String name, int type, String longitude, String latitude, int chan, Long deviceId, Long areaId) {
        this.num = num;
        this.name = name;
        this.type = type;
        this.longitude = longitude;
        this.latitude = latitude;
        this.chan = chan;
        this.deviceId = deviceId;
        this.areaId = areaId;
    }
}

@Entity
@Table(name = "device")
public class DeviceDO extends BaseEntity implements Serializable {
    //主键id
    private Long id;
    //设备编号
    private String num;
    //设备名称
    private String name;
    //设备类型
    private int type;
    //IP地址
    private String IPAddress;
    //端口号
    private int port;
    //设备用户名
    private String userName;
    //设备密码
    private String password;
    //通道号
    private int nchan;
    //组织ID
    private Long areaId;

    @Column(name = "num", columnDefinition = "NVARCHAR2(64)")
    public String getNum() {
        return num;
    }

    public void setNum(String num) {
        this.num = num;
    }

    @Column(name = "name", columnDefinition = "NVARCHAR2(64)")
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Column(name = "type", columnDefinition = "number(16)")
    public int getType() {
        return type;
    }

    public void setType(int type) {
        this.type = type;
    }

    @Column(name = "IP", columnDefinition = "NVARCHAR2(15)")
    public String getIPAddress() {
        return IPAddress;
    }

    public void setIPAddress(String IPAddress) {
        this.IPAddress = IPAddress;
    }

    @Column(name = "port", columnDefinition = "number(4)")
    public int getPort() {
        return port;
    }

    public void setPort(int port) {
        this.port = port;
    }

    @Column(name = "username", columnDefinition = "NVARCHAR2(64)")
    public String getUserName() {
        return userName;
    }

    public void setUserName(String userName) {
        this.userName = userName;
    }

    @Column(name = "password", columnDefinition = "NVARCHAR2(64)")
    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    @Column(name = "nchan", columnDefinition = "number(6)")
    public int getNchan() {
        return nchan;
    }

    public void setNchan(int nchan) {
        this.nchan = nchan;
    }

    @Column(name = "area_id", columnDefinition = "number(16)")
    public Long getAreaId() {
        return areaId;
    }

    public void setAreaId(Long areaId) {
        this.areaId = areaId;
    }

    @Id
    @Column(name = "id", columnDefinition = "number(16)")
    @SequenceGenerator(name = "generator_device_check", sequenceName = "device_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.AUTO,  generator = "generator_device_check")
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public DeviceDO() {
    }

    public DeviceDO(String num, String name, int type, String IPAddress, int port, String userName, String password, int nchan, Long areaId) {
        this.num = num;
        this.name = name;
        this.type = type;
        this.IPAddress = IPAddress;
        this.port = port;
        this.userName = userName;
        this.password = password;
        this.nchan = nchan;
        this.areaId = areaId;
    }
}