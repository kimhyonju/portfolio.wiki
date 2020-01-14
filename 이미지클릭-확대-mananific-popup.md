````<link rel="stylesheet" href="magnific-popup.css">
<script type="text/javascript" src="http://code.jquery.com/jquery-latest.js"></script>
<script src="jquery.magnific-popup.min.js"></script>

<a class="img1" href="http://farm9.staticflickr.com/8241/8589392310_7b6127e243_b.jpg" title="title1">
<img src="http://farm9.staticflickr.com/8241/8589392310_7b6127e243_s.jpg" width=ඓ" height=ඓ" />
</a>
<a class="img1" href="http://farm9.staticflickr.com/8379/8588290361_ecf8c27021_b.jpg" title="title2">
<img src="http://farm9.staticflickr.com/8379/8588290361_ecf8c27021_s.jpg" width=ඓ" height=ඓ" />
</a>
<a class="img1" href="http://farm4.staticflickr.com/3721/9207329484_ba28755ec4_o.jpg">
<img src="http://farm4.staticflickr.com/3721/9207329484_ba28755ec4_o.jpg" width=蔻" height=ඓ" />
</a>

<script type="text/javascript">

    $('.img1').magnificPopup({
       type: 'image',
       closeOnContentClick: true,
       closeBtnInside: true,
       fixedContentPos: true,
       image: {    verticalFit: true    },
       gallery: {   enabled: true    }, // 좌우로 사진 돌려보기 생성
       zoom: {    enabled: true,   duration: 400    }
    });

</script>