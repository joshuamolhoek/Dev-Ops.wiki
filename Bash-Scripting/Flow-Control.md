Conditional Logic

inside your executable file

your statement will look something like this

if rocket-status is failed, then run this

if [ $rocket_status = "failed"  ]

then

     rocket-debug $mission_name

elif [ $rocket_status = "success" ]

then

      echo "This is successful"

else

      echo "The state is not failed or successful"
fi


Conditional Operators

[ COND1 ] && [ COND2 ]

[[ COND1 && COND2 ]]

[ COND1 ] || [ COND2 ]

[[ COND1 || COND2 ]]

examples with the description

[ -e FILE ] - if file exists

[ -d FILE ] - if file exists and is a directory

[ -s FILE ] - if file exists and has size greater than 0

[ -x FILE ] - if the file is executable

[ -w FILE ] - if the file is writeable




