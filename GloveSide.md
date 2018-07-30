*[Scripts](https://github.com/Adjuvo/SenseGlove-Unity/wiki/Documentation) > Util*

Enumerator to indicate if a glove is left- or right handed, or if this data is still missing.

|Index|Enum|Description|
|---|---|---|
|0|Unknown|No data about this glove is available yet. It must still be loaded from the device.|
|1|RightHand|This is a right hand.|
|2|LeftHand|This is a left hand.|

## Examples

    using UnityEngine;
    public class Example : MonoBehaviour
    {
        public SenseGlove_Object senseGlove;

	    // Use this for initialization
	    void Start ()
        {
            this.senseGlove.OnGloveLoaded += SenseGlove_OnGloveLoaded;
	    }

        private void SenseGlove_OnGloveLoaded(object source, System.EventArgs args)
        {
            Debug.Log("Connected to a " + this.senseGlove.GloveData().gloveSide + " Sense Glove");
        }
    }
