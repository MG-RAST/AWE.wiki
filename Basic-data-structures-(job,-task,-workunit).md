# Job

{| class="wikitable"
|-
! Attribute
! Type
! Meaning
! value set or example
|-
| Id
| string
| unique uuid for jobs
| e.g. c779a7f7-953d-4079-8388-591ee2065bad
|-
| Jid
| int
| incremental job id
| 12578
|}


* **Id**: uuid, unique universally

* **Jid**: incremental job id, unique within one awe-server

* **Info**: basic job information, see description below.

* **Tasks**:       []*Task   `bson:"tasks" json:"tasks"`
	Script      script    `bson:"script" json:"-"`
	State       string    `bson:"state" json:"state"`
	Registered  bool      `bson:"-" json:"registered"` //job in memory (not only in mongodb) (assigned on the fly, db value meaningless)
	RemainTasks int       `bson:"remaintasks" json:"remaintasks"`
	UpdateTime  time.Time `bson:"updatetime" json:"updatetime"`
	Notes       string    `bson:"notes" json:"notes"`