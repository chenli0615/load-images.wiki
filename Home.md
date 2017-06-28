
;(function(window){
		
	function LoadImage(){
		this.images=[];
	}
	LoadImage.prototype.preload = function(srcArray,eachCallback,allCallback){
		srcArray = typeof srcArray==="string" ? [srcArray] : srcArray;
		for(var i=0; i<srcArray.length; i++){
			if(typeof srcArray[i] !="string") return;
			this.images[i]=new Image();
			this.images[i].src=srcArray[i];

			eachCallback && eachCallback();

			if(i===srcArray.length-1){
				allCallback && allCallback();
			}
		};
		//console.log(this)
	};

	var loadImageObject=function(){
		return new LoadImage();
	}();
	
	window.loadImageObject = loadImageObject;

})(window)