# Go 语言Map(集合)
Map 是一种无序的键值对的集合。  
Map 最重要的一点是通过 key 来快速检索数据  
Map 是无序的，这是因为 Map 是使用 hash 表来实现的。  
定义 Map
可以使用内建函数 make 也可以使用 map 关键字来定义 Map:

/* 声明变量，默认 map 是 nil */
var map_variable map[key_data_type]value_data_type

/* 使用 make 函数 */
map_variable := make(map[key_data_type]value_data_type)
如果不初始化 map，那么就会创建一个 nil map。nil map 不能用来存放键值对
`package main

import "fmt"

func main() {
    var countryCapitalMap map[string]string /*创建集合 */
    countryCapitalMap = make(map[string]string)

    /* map插入key - value对,各个国家对应的首都 */
    countryCapitalMap [ "France" ] = "Paris"
    countryCapitalMap [ "Italy" ] = "罗马"
    countryCapitalMap [ "Japan" ] = "东京"
    countryCapitalMap [ "India " ] = "新德里"

    /*使用键输出地图值 */ 
    for country := range countryCapitalMap {
        fmt.Println(country, "首都是", countryCapitalMap [country])
    }

    /*查看元素在集合中是否存在 */
    capital, ok := countryCapitalMap [ "美国" ] /*如果确定是真实的,则存在,否则不存在 */
    /*fmt.Println(capital) */
    /*fmt.Println(ok) */
    if (ok) {
        fmt.Println("美国的首都是", capital)
    } else {
        fmt.Println("美国的首都不存在")
    }
}`
# delete() 函数
delete() 函数用于删除集合的元素, 参数为 map 和其对应的 key。
`package main

import "fmt"

func main() {
        /* 创建map */
        countryCapitalMap := map[string]string{"France": "Paris", "Italy": "Rome", "Japan": "Tokyo", "India": "New delhi"}

        fmt.Println("原始地图")

        /* 打印地图 */
        for country := range countryCapitalMap {
                fmt.Println(country, "首都是", countryCapitalMap [ country ])
        }

        /*删除元素*/ delete(countryCapitalMap, "France")
        fmt.Println("法国条目被删除")

        fmt.Println("删除元素后地图")

        /*打印地图*/
        for country := range countryCapitalMap {
                fmt.Println(country, "首都是", countryCapitalMap [ country ])
        }
}`
golang 中 json 转 map
`package commontest  

import (  
    "testing"  
    "encoding/json"  
)  

func TestJson2Map(t *testing.T) {  
    jsonStr := `  
    {  
        "name":"liangyongxing",  
        "age":12  
    }  
    `
    var mapResult map[string]interface{}  
    //使用 json.Unmarshal(data []byte, v interface{})进行转换,返回 error 信息  
    if err := json.Unmarshal([]byte(jsonStr), &mapResult); err != nil {  
        t.Fatal(err)  
    }  
    t.Log(mapResult)  
}` 

`func (this *CombatSpiritBag) UnmarshalJSON(data []byte) error {
	*this = make(map[int64]*CombatSpiritItem, 0)
	if len(data) == 0 {
		return nil
	}

	mpCombatSpiritBag := make(map[string]interface{})
	err := json.Unmarshal(data, &mpCombatSpiritBag)
	if err != nil {
		print(err)
		return err
	}
	for _, v := range mpCombatSpiritBag {
		//k,int64无法转换
		//combatspiritId, _ := strconv.ParseInt(k, 10, 64)
		combatSpiritItem := &CombatSpiritItem{}
		a := v.([]interface{})
		//combatSpiritItem.CombatspiritId = combatspiritId
		combatSpiritItem.CombatspiritId = int64(a[0].(float64))
		combatSpiritItem.Combat = int(a[1].(float64))
		combatSpiritItem.DefenderUserId = int(a[2].(float64))
		combatSpiritItem.IconId = int(a[3].(float64))
		combatSpiritItem.DefenderUserName = string(a[4].(string))
		(*this)[combatSpiritItem.CombatspiritId] = combatSpiritItem
	}
	return nil
}`