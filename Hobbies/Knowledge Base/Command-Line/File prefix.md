- Decrease prefix by 1
	```shell
	for f in [0-9][0-9]*; do
	    [ -e "$f" ] || continue
	    num=$((10#${f:0:2} - 1))
	    if [ "$num" -ge 0 ]; then
	        printf -v new_name "%02d%s" "$num" "${f:2}"
	        mv -n -- "$f" "$new_name"
	    fi
	done
	```
- Increase prefix by 1
	```shell
	files=([0-9][0-9]*)
	for (( i=${#files[@]}-1; i>=0; i-- )); do
	    f="${files[i]}"
	    [ -e "$f" ] || continue
	    num=$((10#${f:0:2} + 1))
	    printf -v new_name "%02d%s" "$num" "${f:2}"
	    mv -n -- "$f" "$new_name"
	done
	```