## Basic figures

:activity;  
\#Color:activity;

-> arrow text;  
-[#color,(dashed|dotted|bold)]->

|Swimlane|  
|#Color|Swimlane|

## Psuedo-States & Partitions

start, end

partition State {  
}

### Shallow history

(A)  
detach  
(A)

## Control

fork  
    :thread-1;  
fork again  
    :thread-2;  
end fork

if (condition) then (true)  
    :pass-activity;  
elseif (condition) then (true)  
    :alt-activity;  
else (false)  
    :fail-activity;  
endif

while (test?)  
    :activity;  
endwhile

repeat  
    :activity;  
repeat while (test?)

## SDL

- :state;
- :invariant}
- :call|
- :input<
- :output>
- :save/
- :code]

