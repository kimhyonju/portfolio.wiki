## 메뉴버튼사이드(후버시 옆으로 길게나옴)
````
<!DOCTYPE html>

<html lang="en" dir="ltr">

  <head>

    <meta charset="utf-8">

    <style>
#quick-bot {
  position: fixed;
  bottom: 60px;
  left: 50px;
  z-index: 1;
}

#quick-bot li {
  overflow: hidden;
  margin-top: 10px;
}

#quick-bot li {
  display: block;
  position: relative;
  padding: 18px 20px;
  border-radius: 50px;
  width:20px;
  transition:all 0.3s;
}

#quick-bot .btn-shop {
  background: #222;
}

#quick-bot .btn-event {
  background: #ffc000;
}

#quick-bot .icon-wrap {
  display: inline-block;
  width: 20px;
  height: 23px;
  background-size: auto 100%;
  vertical-align: middle;
}

#quick-bot li a {
  color: #fff;
}

#quick-bot li a strong {
  display: inline-block;
  position: absolute;
  top: 50%;
  margin-left: 20px;
  transform: translateY(-50%);
  white-space: nowrap;
  vertical-align: middle;
}

#quick-bot li:hover {
  width:160px;
}


    </style>

  </head>

  <body>
    <ul id="quick-bot">
  <li title="쇼핑몰 바로가기" class="btn-shop">
    <a href="">
      <span class="icon-wrap icon-bag" aria-hidden="true"></span>
      <strong>쇼핑몰 바로가기</strong>
    </a>
  </li>
  <li title="진행중인 이벤트" class="btn-event">
    <a href="">
      <span class="icon-wrap icon-bell" aria-hidden="true"></span>
      <strong>진행중인 이벤트</strong>
    </a>
  </li>
</ul>

  </body>

</html>