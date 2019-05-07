# Go 语言Map(集合)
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