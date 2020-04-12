### 소개
백엔드와 프론트엔드가 결합된 Circuit Breaker 기능을 개발

### 개요
ApiGate를 통해 api서버에 데이터를 요청할 때 예외 상황(ex. api서버 address 오기입)으로 인해 Hystrix의 fallbackMethod를 호출하였으나 이 역시 문제가 있을시 프론트엔드에서 직접 api서버로 데이터 요청을 진행 
***
ApiGate -> 문제발생 -> fallbackMethod 가동(Hystrix) -> 문제발생 -> 프론트엔드 -> api서버(CORS적용)로 직접 요청 진행


***
#### Back-end
```
@HystrixCommand(fallbackMethod = "getTempProduct")
public List<Product> getCategoryProducts(long categoryId) throws Exception{
	List<Product> products = null;
	WebClient webClient = builder.build();
	//application.properties에서 api서버의 포트번호를 바꿔 의도적으로 Circuit Breaker 발생시킴
	Mono<List> mono = webClient.get().uri("/api/products/"+categoryId).retrieve().bodyToMono(List.class);
	products = mono.block();
	return products;
}

public List<Product> getTempProduct(long categoryId) throws Exception{
	List<Product> products = new ArrayList<Product>();
	products.add(new Product("Temp-A상품","L",12000));
	products.add(new Product("Temp-B상품","M",15000));
	products.add(new Product("Temp-C상품","S",22000));
	//fallbackMethod 에서도 예외를 발생시킴
	products.get(3);
	return products; 
}
```
#### Front-end
```
function doCircuitBreaker(){
	$.ajax({
		type:'GET',
		url:'http://api.bss.com:58080/api/products/120',
		contentType:'application/x-www-form-urlencoded; charset=UTF-8',
		dataType:'json',
		xhrFields: {
	    	withCredentials: true
		},
		success:function(result){
			console.log(result);
		}
	});
}

$.ajax({
	type:'GET',
	url:'http://m.bss.com:8080/products/120',
	contentType:'application/x-www-form-urlencoded; charset=UTF-8',
	dataType:'json',
	xhrFields: {
    	withCredentials: true
	},
	success:function(result){
		console.log(result);
	},
	error:function(jqXHR){
		//응답코드 500번대는 api서버로 직접 요청을 보낸다.
		if(String(jqXHR.status).startsWith("5")){
			doCircuitBreaker();
		}
	}
});
```