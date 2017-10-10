@Service
public class DeviceServiceImpl implements DeviceService{

    @Autowired
    DeviceRepository deviceRepository;

    /**
     * 添加设备信息
     * @param deviceDO 待添加的设备信息
     */
    @Override
    public void saveDevice(DeviceDO deviceDO) {
        //1.检查组织机构id是否合法、存在
        //2.是否直接根据通道号添加监控点信息
        deviceDO.setCreateTime(new Date());
        deviceDO.setUpdateTime(new Date());
        deviceRepository.save(deviceDO);
    }

    /**
     * 根据一个或多个id删除设备
     * @param ids 设备ids
     */
    @Override
    public void delDeviceBatch(List<Long> ids) {
        //1.检查设备ids是否属于同一个组织机构id
        //2.删除所有设备下的监控点信息，包括关联关系
        //3.删除所有设备信息
        deviceRepository.deleteDeviceBatch(ids);
    }

    /**
     * 根据组织机构id获取设备列表
     * @param resourceBO areaId 组织id start limit
     * @return 组织机构下设备信息列表
     */
    @Override
    public BasePage<DeviceDO> getDeviceListByAreaId(ResourceBO resourceBO) {
        //1.检查组织机构id是否合法、存在
        //2.获取设备列表 分页信息
        Pageable pageable = resourceBO.getPageable();
        Long areaId = resourceBO.getAreaId();
        System.out.println(areaId);
        //检查pageable 参数
        List<DeviceDO> list = deviceRepository.getDeviceByAreaIdAndPage(areaId,pageable);
        Long cnt = deviceRepository.getDeviceByAreaIdCount(areaId);
        BasePage<DeviceDO> result = new BasePage<>();
        result.setList(list);
        result.setTotal(cnt);
        return result;
    }

    /**
     * 根据设备IP或者设备名称获取设备列表
     * @param resourceBO name areaId start limit
     * @return 相关IP或者设备名称的设备信息列表
     */
    @Override
    public BasePage<DeviceDO> getDeviceListByName(ResourceBO resourceBO) {
        //1.查询ip或者设备名称 获取分页列表
        Pageable pageable = resourceBO.getPageable();
        String name = resourceBO.getName();
        System.out.println(name);
        //检查pageable 参数
        if(name == null){
            System.out.print("kong");
            return null;
        }
        List<DeviceDO> list = deviceRepository.getDeviceByNameAndPage(name,pageable);
        Long cnt = deviceRepository.getDeviceByNameCount(name);
        BasePage<DeviceDO> result = new BasePage<>();
        result.setList(list);
        result.setTotal(cnt);
        return result;
    }

    /**
     * 根据id更新设备信息
     * @param deviceDO 更新的设备信息
     */
    @Override
    public void updateDevice(DeviceDO deviceDO) {
        //根据id更新信息
        //检查组织id是否合法
        deviceRepository.save(deviceDO);
    }
}


//1.	添加设备
//2.	批量删除设备
//3.	获取设备列表 分页
//4.	搜索设备列表
//5.	修改设备信息
@Api
@RestController
@RequestMapping("/deviceService")
public class DeviceController {

    @Autowired
    private DeviceService deviceService;

    @RequestMapping(value = "/device/add",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<DeviceDO> saveDevice(@RequestBody String params) {

        System.out.println(params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.DEVICE_ADD_NORMAL;
        String msg = MessageConstant.DEVICE_ADD_SUCCESS;
        DeviceDO data = null;

        DeviceDO deviceDO = JSON.parseObject(params, DeviceDO.class);

//        //2.检查设备信息所有字段是否为空，是否合法 ip地址
//        Device device = JSON.parseObject(s, Device.class);
        //3.检查组织机构id是否合法、存在
//        4.执行保存
        deviceService.saveDevice(deviceDO);
        data = deviceDO;

        return new BaseResult<>(type, code, msg,data);
//       异常： 1.参数不合法 2.不存机构 3.保存不成功
    }

    @RequestMapping(value = "/device/update",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<DeviceDO> updateDevice(@RequestBody String params) {

        System.out.println(params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.DEVICE_UPDATE_NORMAL;
        String msg = MessageConstant.DEVICE_UPDATE_SUCCESS;
        DeviceDO data = null;

        //1.json字符串转换为对象时做异常处理
        DeviceDO deviceDO = JSON.parseObject(params, DeviceDO.class);
        //2.检查设备信息所有字段是否为空，是否合法
        deviceService.updateDevice(deviceDO);
        //3.检查组织机构id是否合法、存在
        data = deviceDO;

        return new BaseResult<>(type, code, msg,data);
    }

    @RequestMapping(value = "/device/delete",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<List<Long>> delDeviceBatch(@RequestBody String params) {

        System.out.println(params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.DEVICE_DELETE_NORMAL;
        String msg = MessageConstant.DEVICE_DELETE_SUCCESS;
        List<Long> data = null;

        //1.json字符串转换为对象时做异常处理
        BatchVO batchVO = JSON.parseObject(params, BatchVO.class);
        //2.检查设备信息所有字段是否为空，是否合法
        List<Long> ids = batchVO.getIds();
        //3.检查组织机构id是否合法、存在 + 检查设备ids是否属于同一个组织机构id
        deviceService.delDeviceBatch(ids);
//        返回删除设备信息
        data = ids;

        return new BaseResult<>(type, code, msg,data);
    }

    @RequestMapping(value = "/device/list/{areaId}",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<BasePage<DeviceDO>> getDeviceListByAreaId(@PathVariable("areaId") Long areaId,@RequestBody String params) {

        System.out.println(areaId);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.DEVICE_GETBYAREAID_NORMAL;
        String msg = MessageConstant.DEVICE_GETBYAREAID_SUCCESS;
        BasePage<DeviceDO> data = null;

//        page size
        Pageable pageable =  JSON.parseObject(params, PageRequest.class);

        System.out.println(pageable.toString());
        //1.json字符串转换为对象时做异常处理
        //检查过来的是否是组织机构id
        //2.检查设备信息所有字段是否为空，是否合法
        //3.检查组织机构id是否合法、存在
        ResourceBO resourceBO = new ResourceBO(pageable,areaId);
        data = deviceService.getDeviceListByAreaId(resourceBO);

        return new BaseResult<>(type, code, msg,data);
    }

    @RequestMapping(value = "/device/search/{name}",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<BasePage<DeviceDO>> getDeviceListByName(@PathVariable("name") String name,@RequestBody String params) {

        System.out.println(name);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.DEVICE_GETBYNAME_NORMAL;
        String msg = MessageConstant.DEVICE_SEARCH_SUCCESS;
        BasePage<DeviceDO> data = null;

        Pageable pageable =  JSON.parseObject(params, PageRequest.class);

        //1.json字符串转换为对象时做异常处理
        //2.检查设备信息所有字段是否为空，是否合法
        //3.检查组织机构id是否合法、存在
        ResourceBO resourceBO = new ResourceBO(pageable,name);
        data = deviceService.getDeviceListByName(resourceBO);

        return new BaseResult<>(type, code, msg,data);
    }

    /*@RequestMapping(value = "/test",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public String saveDevice1() {
        System.out.println("test");
        return "设备添加成功";
//       异常： 1.参数不合法 2.不存机构 3.保存不成功
    }*/
}

@Service
public class PointServiceImpl implements PointService {

/*    @Autowired
    PointRepository pointRepository;

    @Autowired
    DeviceRepository deviceRepository;
    *//**
     * 根据设备id添加监控点信息
     * @param deviceId 设备id
     *//*
    @Override
    public List<PointDO> savePoint(Long deviceId) {

        DeviceDO deviceDO = deviceRepository.getDeviceByDeviceId(deviceId);
        int cnt = deviceDO.getNchan();
        for(int i = 1; i <= cnt; i++){
            PointDO pointDO = new PointDO();
            pointDO.setNum(UUID.randomUUID().toString());
            pointDO.setName(deviceDO.getName()+i);
            pointDO.setType(deviceDO.getType());
            pointDO.setChan(i);
            pointDO.setDeviceId(deviceId);
            pointDO.setDeleted(false);
            pointRepository.save(pointDO);
        }

//        return pointRepository.getPointsByDeviceId(deviceId);

        return null;
    }

    *//**
     * 根据id更新监控点信息
     * @param pointDO 更新的监控点信息
     *//*
    @Override
    public boolean updatePoint(PointDO pointDO) {

        //检查point 信息
        if(pointRepository.existPoint(pointDO.getId())!=1){
            return false;
        }

        pointRepository.save(pointDO);
        return  true;
    }

    *//**
     * 获取可添加的监控点
     * @param areaId
     * @return 监控点信息列表
     *//*
    @Override
    public List<PointDO> getAvailablePoints(Long areaId) {

        return null;
    }

    *//**
     * 根据监控区域id 获取监控点信息列表
     * @param resourceBO areaId 组织id start limit
     * @return 组织机构下设备信息列表
     *//*
    @Override
    public BasePage<ResourceBO> getPointListByAreaId(ResourceBO resourceBO) {

        return null;
    }

    *//**
     * 根据监控点IP或者监控点名称获取监控点信息列表
     * @param resourceBO name areaId start limit
     * @return 相关IP或者设备名称的设备信息列表
     *//*
    @Override
    public BasePage<ResourceBO> getPointListByName(ResourceBO resourceBO) {

        return null;
    }

    *//**
     * 根据监控点IP或者监控点名称获取监控点信息列表
     * @param connectBO areaId ids option
     * @return 相关IP或者设备名称的设备信息列表
     *//*
    @Override
    public void connectPoint(ConnectBO connectBO) {

    }*/
}


//1.	远程配置 根据设备id新增监控点信息
//2.	根据监控区域id 获取监控点信息列表 分页
//3.	根据监控区域id和监控点ids option 批量关联或取消关联
//4.	搜索监控点信息 areaId 下 关联的监控点信息
//5.	修改监控点信息
//6.    根据areaid 获取可添加监控点信息
@Api
@RestController
@RequestMapping("/pointService")
public class PointController {
/*
        @Autowired
        PointService pointService;

        @Autowired
        AreaService areaService;

    @RequestMapping(value = "/point/add/{deviceId}",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<List<PointDO>> savePoint(@PathVariable("deviceId") Long deviceId) {

        System.out.println(deviceId);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.POINT_ADD_NORMAL;
        String msg = MessageConstant.POINT_ADD_SUCCESS;
        List<PointDO> data = null;

        //检查设备id是否存在
        if(!areaService.existArea(deviceId)){
            code =  CodeConstant.DEVICEID_NOT_EXIST;
            msg = MessageConstant.DEVICEID_NOTEXIST;
            return new BaseResult<>(type, code, msg,data);
        }

        //ip是否合法

        data = pointService.savePoint(deviceId);

        return new BaseResult<>(type, code, msg,data);

    }

    @RequestMapping(value = "/point/update",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<PointDO> updatePoint(@RequestBody String params) {

        System.out.println(params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.POINT_UPDATE_NORMAL;
        String msg =MessageConstant.POINT_UPDATE_SUCCESS;
        PointDO data = null;

        data = JSON.parseObject(params, PointDO.class);
        //检查更新数据

        //更新数据结果
        boolean result = pointService.updatePoint(data);
        if(!result){
            code =  CodeConstant.POINT_UPDATE_FAIL;
            msg =MessageConstant.POINT_UPDATE_FAIL;
        }

        return new BaseResult<>(type, code, msg,data);

    }

    @RequestMapping(value = "/point/list/available/{areaId}",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<List<PointDO>> getAvailableConnectPoint(@PathVariable("areaId") Long areaId) {

        System.out.println(areaId);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.POINT_GET_AVAILABLE_NORMAL;
        String msg = MessageConstant.POINT_GETAVAILABLE_SUCCESS;
        List<PointDO> data = null;


       //检查是否是监控区域id
        boolean is = false;
        if(is){
            code =  CodeConstant.AREA_ID_ERROR;
            msg = MessageConstant.AREA_ID_ERROR;
            return new BaseResult<>(type, code, msg,data);
        }

        //获取上级组织机构id

        //获取监控点列表 传的值不对
        data = pointService.getAvailablePoints(areaId);
        if(data == null){
            code =  CodeConstant.NO_AVAILABLE_POINT;
            msg = MessageConstant.NO_AVAILABLE_POINT;
        }
        return new BaseResult<>(type, code, msg,data);
    }

    @RequestMapping(value = "/point/list/connected",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<BasePage<PointDO>> getConnectedPoint(@RequestBody String params) {

        System.out.println(params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.POINT_GET_CONNECTED_NORMAL;
        String msg = MessageConstant.POINT_GETCONNECTED_SUCCESS;
        BasePage<PointDO> data = null;

        //检查是否是监控区域id

        ResourceBO resourceBO =  JSON.parseObject(params, ResourceBO.class);

        System.out.println(resourceBO.getPageable().toString());
        PointDO pointDO = new PointDO( "num112", "test", 1, "333L", "333L", 1, 44L, 1L);
        PointDO pointDO1 = new PointDO( "num112", "test", 1, "333L", "333L", 1, 44L, 1L);
        List<PointDO> list = new ArrayList<>();
        list.add(pointDO);
        list.add(pointDO1);
        BasePage<PointDO> page = new BasePage<>();
        page.setList(list);
        data = page;

        return new BaseResult<>(type, code, msg,data);
    }

    @RequestMapping(value = "/point/connect/{areaId}/{option}",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<List<Long>> connectPointBatch(@PathVariable("areaId")Long areaId,@PathVariable("option")int option,@RequestBody String params) {

        System.out.println(areaId+" : "+ params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.POINT_CONNECT_NORMAL;
        String msg = MessageConstant.POINT_CONNECT_SUCCESS;
        List<Long> data = null;

        BatchVO batchVO = JSON.parseObject(params, BatchVO.class);

        //检查是否是监控区域id
        // 检查监控点是否为这个状态
        // 关联
        data = batchVO.getIds();

        return new BaseResult<>(type, code, msg,data);
    }

    @RequestMapping(value = "/point/search",  method = RequestMethod.POST, produces = {"application/json;charset=UTF-8"})
    @ResponseBody
    public BaseResult<BasePage<PointDO>> getDeviceListByName(@RequestBody String params) {

        System.out.println(params);
        int type = ConstParameter.DEVICE_TYPE;
        String code =  CodeConstant.POINT_SEARCH_NORMAL;
        String msg = MessageConstant.POINT_SEARCH_SUCCESS;
        BasePage<PointDO> data =  new BasePage<>();

        //2.检查设备信息所有字段是否为空，是否合法

        ResourceBO resourceBO = JSON.parseObject(params, ResourceBO.class);
        PointDO pointDO = new PointDO( "num112", "test", 1, "333L", "333L", 1, 44L, 1L);
        PointDO pointDO1 = new PointDO( "num112", "test", 1, "333L", "333L", 1, 44L, 1L);
        List<PointDO> list = new ArrayList<>();
        list.add(pointDO);
        list.add(pointDO1);
        data.setList(list);

        return new BaseResult<>(type, code, msg,data);
    }*/

  /*  {
        "id": 1,
            "num": "num112",
            "name": "test",
            "type": 1,
            "longitude": "333L",
            "latitude": "333L",
            "chan": 1,
            "deviceId": 44,
            "areaId": 1
    }*/
}