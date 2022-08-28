# Templating Engine changes
## PACKAGE rman_tmplts

### Procedure `parsehtml_list_struc(text IN CLOB, ret_txt OUT CLOB);` 
Steps
1. calls `get_enum_frame(ret_txt, frame_start, frame_stop);` looks for `<!--OVR_ENUM_START-->` and `<!--OVR_ENUM_STOP-->` tags
2. finds index of `<ol>|</ol>|<li>` recursively
3. Depending on tag increments counter and depth
4. apply replacement texts to CLOB





