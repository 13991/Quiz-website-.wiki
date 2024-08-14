document.querySelector('.check-answer').addEventListener('click', function() {
    const correctAnswer = 'A'; // Assuming A is the correct answer
    const selectedOption = document.querySelector('input[name="answer"]:checked');

    if (selectedOption) {
        if (selectedOption.value === correctAnswer) {
            alert('Correct!');
        } else {
            alert('Incorrect!');
        }
    } else {
        alert('Please select an option!');
    }
});
