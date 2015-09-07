### godaddy dns settings:

https://dns.godaddy.com/ZoneFile.aspx?zone=FLVNT.COM

    flvnt.com
    app              app.flvnt.com

-----

### amazon-aws settings:

http://console.aws.amazon.com/ec2/home?region=us-west-2#s=LoadBalancers

    dns            web-prod-1339040817.us-west-2.elb.amazonaws.com (A Record)
    port config    80 (HTTP) forwarding to 3300 (HTTP)
                   3000 (HTTP) forwarding to 3000 (HTTP)
                   3001 (HTTP) forwarding to 3001 (HTTP)
                   9000 (HTTP) forwarding to 3001 (HTTP)
                   9001 (HTTP) forwarding to 3001 (HTTP)
    zone           us-west-2a
    instances      i-0c151f05    web-prod    us-west-2a


-----


### getsentry.com settings:
    account              flvnt (eng@flvnt.com)
    project              web-prod
    platform             nodejs
    team                 flvnt
    allowed domains      http://app.flvnt.com
                         http://flvnt.com
    api key:
    [todo]
    [todo]


-----


### mixpanel settings:

#### web-prod
    name    web-prod
    url     http://app.flvnt.com
    token   [todo]
    apikey  [todo]

snippet:
```
<script type="text/javascript">
(function(e,b){if(!b.__SV){var a,f,i,g;window.mixpanel=b;a=e.createElement("script");a.type="text/javascript";a.async=!0;a.src=("https:"===e.location.protocol?"https:":"http:")+'//cdn.mxpnl.com/libs/mixpanel-2.2.min.js';f=e.getElementsByTagName("script")[0];f.parentNode.insertBefore(a,f);b._i=[];b.init=function(a,e,d){function f(b,h){var a=h.split(".");2==a.length&&(b=b[a[0]],h=a[1]);b[h]=function(){b.push([h].concat(Array.prototype.slice.call(arguments,0)))}}var c=b;"undefined"!==
typeof d?c=b[d]=[]:d="mixpanel";c.people=c.people||[];c.toString=function(b){var a="mixpanel";"mixpanel"!==d&&(a+="."+d);b||(a+=" (stub)");return a};c.people.toString=function(){return c.toString(1)+".people (stub)"};i="disable track track_pageview track_links track_forms register register_once alias unregister identify name_tag set_config people.set people.set_once people.increment people.append people.track_charge people.clear_charges people.delete_user".split(" ");for(g=0;g<i.length;g++)f(c,i[g]);
b._i.push([a,e,d])};b.__SV=1.2}})(document,window.mixpanel||[]);
mixpanel.init("[todo]");
</script>
```

#### web-stage
    name    web-stage
    url     http://flvnt-stage.com
    token   [todo]
    apikey  [todo]

snippet:
```
<script type="text/javascript">
(function(e,b){if(!b.__SV){var a,f,i,g;window.mixpanel=b;a=e.createElement("script");a.type="text/javascript";a.async=!0;a.src=("https:"===e.location.protocol?"https:":"http:")+'//cdn.mxpnl.com/libs/mixpanel-2.2.min.js';f=e.getElementsByTagName("script")[0];f.parentNode.insertBefore(a,f);b._i=[];b.init=function(a,e,d){function f(b,h){var a=h.split(".");2==a.length&&(b=b[a[0]],h=a[1]);b[h]=function(){b.push([h].concat(Array.prototype.slice.call(arguments,0)))}}var c=b;"undefined"!==
typeof d?c=b[d]=[]:d="mixpanel";c.people=c.people||[];c.toString=function(b){var a="mixpanel";"mixpanel"!==d&&(a+="."+d);b||(a+=" (stub)");return a};c.people.toString=function(){return c.toString(1)+".people (stub)"};i="disable track track_pageview track_links track_forms register register_once alias unregister identify name_tag set_config people.set people.set_once people.increment people.append people.track_charge people.clear_charges people.delete_user".split(" ");for(g=0;g<i.length;g++)f(c,i[g]);
b._i.push([a,e,d])};b.__SV=1.2}})(document,window.mixpanel||[]);
mixpanel.init("[todo]");
</script>
```

-----

### woopra settings:

#### web-prod
    settings: https://www.woopra.com/members/settings/project?project=app.flvnt.com
    project:  https://woopra.com/live/project/app.flvnt.com
    name    web-prod
    domain  app.flvnt.com
    app-id  [todo]
    secret  [todo]

snippet:
```
<script>
(function(){
  var t,i,e,n=window,o=document,a=arguments,s="script",r=["config","track","identify","visit","push","call","trackForm","trackClick"],c=function(){var t,i=this;for(i._e=[],t=0;r.length>t;t++)(function(t){i[t]=function(){return i._e.push([t].concat(Array.prototype.slice.call(arguments,0))),i}})(r[t])};for(n._w=n._w||{},t=0;a.length>t;t++)n._w[a[t]]=n[a[t]]=n[a[t]]||new c;i=o.createElement(s),i.async=1,i.src="//static.woopra.com/js/t/5.js",e=o.getElementsByTagName(s)[0],e.parentNode.insertBefore(i,e)
})("woopra");

woopra.config({domain: 'app.flvnt.com'});
woopra.track();
</script>
```

-----


### segment.io settings:

#### web-prod
    organization       flvnt
    project            web-prod
    url                http://app.flvnt.com
    token              [todo]

snippet:
```
<script type="text/javascript">
window.analytics||(window.analytics=[]),window.analytics.methods=["identify","track","trackLink","trackForm","trackClick","trackSubmit","page","pageview","ab","alias","ready","group","on","once","off"],window.analytics.factory=function(t){return function(){var a=Array.prototype.slice.call(arguments);return a.unshift(t),window.analytics.push(a),window.analytics}};for(var i=0;window.analytics.methods.length>i;i++){var method=window.analytics.methods[i];window.analytics[method]=window.analytics.factory(method)}window.analytics.load=function(t){var a=document.createElement("script");a.type="text/javascript",a.async=!0,a.src=("https:"===document.location.protocol?"https://":"http://")+"d2dq2ahtl5zl1z.cloudfront.net/analytics.js/v1/"+t+"/analytics.min.js";var n=document.getElementsByTagName("script")[0];n.parentNode.insertBefore(a,n)},window.analytics.SNIPPET_VERSION="2.0.8",
window.analytics.load("[todo]");
window.analytics.page();
</script>
```

#### web-stage
    organization       flvnt
    project            web-stage
    url                http://app.flvnt-stage.com
    token              [todo]

snippet:
```
<script type="text/javascript">
window.analytics||(window.analytics=[]),window.analytics.methods=["identify","track","trackLink","trackForm","trackClick","trackSubmit","page","pageview","ab","alias","ready","group","on","once","off"],window.analytics.factory=function(t){return function(){var a=Array.prototype.slice.call(arguments);return a.unshift(t),window.analytics.push(a),window.analytics}};for(var i=0;window.analytics.methods.length>i;i++){var method=window.analytics.methods[i];window.analytics[method]=window.analytics.factory(method)}window.analytics.load=function(t){var a=document.createElement("script");a.type="text/javascript",a.async=!0,a.src=("https:"===document.location.protocol?"https://":"http://")+"d2dq2ahtl5zl1z.cloudfront.net/analytics.js/v1/"+t+"/analytics.min.js";var n=document.getElementsByTagName("script")[0];n.parentNode.insertBefore(a,n)},window.analytics.SNIPPET_VERSION="2.0.8",
window.analytics.load("[todo]");
window.analytics.page();
</script>
```


-----


### filepicker.io

#### web-local
    url             https://developers.inkfilepicker.com/apps/[todo]
    apikey          [todo]

#### web-stage
    url             https://developers.inkfilepicker.com/apps/[todo]
    apikey          [todo]

#### web-prod
    url             https://developers.inkfilepicker.com/apps/[todo]
    apikey          [todo]


<br><br>


-----


### facebook-app:

#### [web-prod](http://developers.facebook.com/apps/1705830562981686/)
    name        web-prod
    url         http://app.flvnt.com/_oauth?facebook=close
    admin       (http://developers.facebook.com/apps/1705830562981686/)[http://developers.facebook.com/apps/1705830562981686/]
    client-id   1705830562981686
    secret      865f7e1bbde79da355d162557af9aa34


-----


### instagram-app:

#### [web-prod](http://instagram.com/developer/clients/e5246b1daf44451abc4ce26eaeb771ff/edit/)
    name        web-prod
    url         http://app.flvnt.com/_oauth?instagram=close
    admin       (http://instagram.com/developer/clients/e5246b1daf44451abc4ce26eaeb771ff/edit/)[http://instagram.com/developer/clients/e5246b1daf44451abc4ce26eaeb771ff/edit/]
    client-id   e5246b1daf44451abc4ce26eaeb771ff
    secret      97391696cdd74d498a8e3cb153f4cfa1


-----


### twitter-app:

#### [web-prod](http://apps.twitter.com/app/8759818)
    name        web-prod
    url         http://app.flvnt.com/_oauth?twitter=close
    admin       (http://apps.twitter.com/app/8759818)[http://apps.twitter.com/app/8759818]
    client-id   GzWOXMVeqzbuKZeX9DIcEpBsZ
    secret      WQcR2l0tLbVC1q1q0MyW2b1XbgyWIDTiqBhalq8GO3IMSAtpsP


----


### pinterest

#### developers.pinterest.com
https://developers.pinterest.com/manage/[todo]/

    app-id: [todo]