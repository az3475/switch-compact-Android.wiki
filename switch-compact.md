Welcome to the switch-compact-Android wiki!
 <androidx.appcompat.widget.SwitchCompat
        android:id="@+id/btnlang"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentEnd="true"
        android:layout_marginTop="@dimen/_10sdp"
        android:layout_marginRight="@dimen/_15sdp"
        android:text="@string/user"
        android:textColor="@color/white"
        android:thumb="@drawable/thumb1"
        app:switchPadding="10dp"
        app:track="@drawable/track1" />


//ktolin code

 btnlang.setOnCheckedChangeListener { buttonView, isChecked ->
            if (isChecked) {
                btnlang.setText(R.string.community_mobilizer)
                layoutuser.visibility = GONE
                layoutcommunity.visibility = VISIBLE
            } else {
                btnlang.setText(R.string.user)
                layoutuser.visibility = VISIBLE
                layoutcommunity.visibility = GONE
            }
        }
