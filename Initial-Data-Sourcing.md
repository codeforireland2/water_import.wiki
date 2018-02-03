Irish Water Website: 

1. https://www.water.ie/water-supply/water-quality/
2. url: https://www.water.ie/water-supply/water-quality/results/?act=findAddress&lat=&long=&wq-address=Phibsborough 
       METHOD: GET
       -> Response: 


         `HTTP/1.1 302 Found`
         `Server: Roxen`
         `Vary: *`
         `Vary: Accept-Encoding`
         `Content-Type: text/html; charset=UTF-8`
         `Content-Encoding: gzip`
         `Date: Thu, 01 Feb 2018 21:06:01 GMT`
         `Location: https://www.water.ie/water-supply/water-quality/results/index.xml?act=getZone&long=-697935.358646948&lat=7049722.29593245`
         `Expires: Wed, 01 Feb 2017 15:06:01 GMT`
         `Transfer-Encoding: chunked`
         `Accept-Ranges: bytes`
         `Connection: keep-alive`
         `Last-Modified: Thu, 01 Feb 2018 21:06:01 GMT`
       
You are able to use the Location parameter in the response header to get the zone details and the access needed for the third url
    
3. url: https://www.water.ie/water-supply/water-quality/results/summary/allresults.xml?filter=1&wq-date-from=01-Jan-2017&wq-date-to=31-Dec-2017&wq-parameter=
          METHOD: GET

