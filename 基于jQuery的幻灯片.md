<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <style>
    *{
        margin: 0;
        padding: 0;
    }
#carousel-example {
    width:100%;
    height:500px;
    position:relative;
}
.carousel-inner {
    width:100%;
    height:500px;
}
.carousel-inner img {
    width:100%;
    height:500px;
    position:absolute;
    top:0px;
    left:0px;
}
.carousel-indicators{
    width:285px;
    position: absolute;
    bottom: 10px;
    left: 10px;
    z-index:5;
}
.carousel-indicators li {
    cursor:pointer;
    width:20px;
    height:20px;
    border-radius: 10px;
    float:left;
    list-style:none;
    text-align:center;
    background: #fff;
    color: #000;
    margin:0px 5px 0px 0px;
    line-height: 20px;
}
.carousel-indicators .active{
    background: orange;
    color: #fff;
}
#left {
    width:30px;
    height:100px;
    font-size:60px;
    line-height:100px;
    text-align:center;
    color:#fff;
    position:absolute;
    top:200px;
    left:10px;
    cursor:pointer;
    z-index:99;
    opacity:0.4;
}
#right {
    width:30px;
    height:100px;
    font-size:60px;
    line-height:100px;
    text-align:center;
    color:#fff;
    position:absolute;
    top:200px;
    right:25px;
    cursor:pointer;
    z-index:99;
    opacity:0.4;
}
    </style>
  </head>
  <body>
    <div id="carousel-example">
        <div id="left">&lt;</div>
        <div class="carousel-inner">
            <a href="#"><img src="images/5.jpg"></a>
            <a href="#"><img src="images/6.jpg"></a>
            <a href="#"><img src="images/7.jpg"></a>
            <a href="#"><img src="images/8.jpg"></a>
        </div>
        <div id="right">&gt;</div>
        <ul class="carousel-indicators">
            <li class="active">1</li>
            <li>2</li>
            <li>3</li>
            <li>4</li>
        </ul>
    </div>
<br/>
<script src="http://code.jquery.com/jquery-1.12.4.min.js" integrity="sha256-ZosEbRLbNQzLpnKIkEdrPv7lOy9C27hHQ+Xp8a4MxAQ=" crossorigin="anonymous"></script>
<script type="text/javascript">
;(function(){  
var t;
var index = 0;
t = setInterval(autoPlay, 2000);
//自动播放
function autoPlay(){
    index++;
    if (index > 3){
        index = 0;
    }
    $('.carousel-inner > a').eq(index).fadeIn(1000).siblings().fadeOut(1000);
    $('.carousel-indicators > li').eq(index).addClass('active').siblings().removeClass();
};
//圆点定位
$('.carousel-indicators > li').on('click', function(){
    var index = $(this).index();
    $(this).addClass('active').siblings().removeClass();
    $('.carousel-inner > a').eq(index).fadeIn().siblings().fadeOut();
});
//上一张
$('#left').on('click', function(){
    index--;
    if (index < 0){
        index = 3;
    }
    $('.carousel-inner > a').eq(index).fadeIn().siblings().fadeOut();
    $('.carousel-indicators > li').eq(index).addClass('active').siblings().removeClass();
});
//下一张
$('#right').on('click', function(){
    index++;
    if (index > 3){
        index = 0;
    }
    $('.carousel-inner > a').eq(index).fadeIn().siblings().fadeOut();
    $('.carousel-indicators > li').eq(index).addClass('active').siblings().removeClass();
});
//鼠标移入关闭计时器
$('.carousel-indicators > li, .carousel-inner > a > img, #left, #right').hover(
    function(){
        clearInterval(t);
    },
    function(){
       t = setInterval(autoPlay, 2000); 
    }
    );
//左右图标变亮变暗
    $('#left, #right').hover(
    function(){
        $('#left, #right').css('opacity',1);
    },
    function(){
        $('#left, #right').css('opacity',0.4);  
    }
    )
})();
  </script>
  </body>
</html>
