# Using AJAX with fancybox pop-up

[Fancybox 2.0 documentation](https://web.archive.org/web/20210320162609/http://fancyapps.com/fancybox/#docs)

Based on code from fork publication plugin:
```javascript
if (!jq) {
	var jq = $;
}

String.prototype.nohtml = function () {
	return this + (this.indexOf('?') == -1 ? '?' : '&') + 'no_html=1';
};

jQuery(document).ready(function(jq){
	var $ = jq;

	$('#fork-this').fancybox({
		type: 'ajax',
		width: 600,
		height: 400,
		scrolling: false,
		autoSize: false,
		fitToView: false,
		titleShow: false,
		tpl: {
			wrap:'<div class="fancybox-wrap"><div class="fancybox-skin"><div class="fancybox-outer"><div id="sbox-content" class="fancybox-inner"></div></div></div></div>'
		},
		beforeLoad: function() {
			href = $(this).attr('href');
			$(this).attr('href', href.nohtml());
		}
	});
});
```