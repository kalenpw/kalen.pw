<template>
    <div class="container px-4 pt-4">
        <p class="lead">
            Intentionally blank :)
        </p>
    </div>
</template>

<script>
export default {
    name: "Site content",
    computed: {
        age: function calculateAge() {
            let birthday = new Date(799417616000);
            var ageDifMs = Date.now() - birthday;
            var ageDate = new Date(ageDifMs); // miliseconds from epoch
            return Math.abs(ageDate.getUTCFullYear() - 1970);
        },
    },
};
</script>
