<!DOCTYPE html>
<html>
  <head>
    <title>KT맵 JavaScript API v3 Example: InfoWindow</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no" />
    <style type="text/css">
      html { height: 100% }
      body { height: 100%; margin: 0; padding: 0 }
      #map_div { height: 100% }
      .ts { line-height: 17px; font-family: '돋움',Dotum,Helvetica,Sans-serif;}
      .ts tr td { border : 0px; font-size : 12px;}
    </style>
    <script type="text/javascript" src="https://gis.kt.com/maps/v3.0/sdk.js?key=8f890813438d9821291540fd77b92b0d3f5747208a05374bfae4373a7f402c31d4dced8f"></script>
    <script type="text/javascript">
      function moveToKT() {
        this.panTo(new olleh.maps.UTMK(965913.7, 1928949.52));
      }

      function initialize() {
        var royalpalacePos = new olleh.maps.UTMK(953823.7, 1953435.52);
        var mapOpts = {
          center: royalpalacePos,
          zoom: 9,
          mapTypeId: 'ROADMAP'
        };
        var map = new olleh.maps.Map(document.getElementById('map_div'), mapOpts);
        
        var tmpl = '<div style="font-family: dotum, arial, sans-serif;font-size: 18px; font-weight: bold;margin-bottom: 5px;">#{title}</div>' +
        '<table style="border-spacing: 2px; border: 0px"><tbody><tr>' +
        '<td style="width: 40px; color:#767676;padding-right:12px">사이트</td>' +
        '<td><a href="#{url}">홈페이지</a></td></tr>' +
        '<tr><td style="color:#767676;padding-right:12px">주소</td>' +
        '<td><span>#{addr} - #{tel}</span></td></tr>' +
        '<tr><td style="color:#767676;padding-right:12px">소개</td>' +
        '<td style=""><span>#{desc}</span></td></tr>' +
        '<tr><td style="color:#767676;padding-right:12px">출처</td>' +
        '<td><a href="http://www.visitkorea.or.kr">visitkorea.or.kr</a></td>' +
        '</tr></tbody></table>';
        
        var data = {
             title: '경복궁',
             url: 'http://www.royalpalace.go.kr/html/main/main.jsp',
             addr: '서울특별시 종로구 사직로9길 22 (필운동)',
             tel: '(02)3700-3904',
             desc: '경복궁은 1395년 태조 이성계에 의해서 새로운 조선왕조의 법궁으로 지어졌다. 경복궁은 동궐(창덕궁)이나 서궐(경희궁)에 비해 위치가 ...'
        };
        var info = new olleh.maps.overlay.InfoWindow({
          maxWidth: 400,
          position: royalpalacePos,
          content: olleh.maps.util.applyTemplate(tmpl, data)
        });
        
        info.open(map);
      
        window.map = map;
      
      }
      window.onload = initialize;
    </script>
  </head>
  <body>
    <div id="map_div"></div>
  </body>
</html>
