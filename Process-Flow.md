

## Precept Grade
DOM hierarchy is matched against lists of elements.

```mermaid
flowchart TB

window-.-selector
subgraph selector
 direction TB
 parent--depth-->child
 child--maxRes-->parent
end

grade("sanitize, transform")
selector-->grade-->a

subgraph type
  direction TB
  a("1x: structure, visibility")
  grade-.-tag{blacklist}
  a-->b{interactive}
  b--no---poster("2x: img, text")
  b--yes---native("3x: form, video")
  native-->c{cors}
end

c-.yes-.->CSS3DRenderer
c--no--->html-to-image
poster-->html-to-image
a-->loader
```

## Sync Frame
Update media queue and synthetic events.
```mermaid
stateDiagram
direction LR

[*] --> reflow: ux event

state reflow {
  queue
 }

queue --> update

state update {
  targets
  rects
 }

rects --> render
targets --> raycast: capture

    
state mouseevent {
  raycast --> dispatch: bubble
}

dispatch --> [*]

mapcontrols --> render: change
note right of render :syncFPS
    
```