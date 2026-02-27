<template>
  <div class="account-page-wrapper">
    <div class="account-card">
      <div class="account-header">
        <h2 class="heading h3">Деталі акаунту</h2>
      </div>
      <form class="account-info-wrapper" @submit.prevent="saveChanges">
        <label for="wf-user-account-email" class="field-label">Пошта</label>
        <input v-model="user.email" disabled class="text-field w-input w-input-disabled" type="email" id="wf-user-account-email" autocomplete="username" required />

        <label for="wf-user-account-name" class="field-label">Ім'я</label>
        <input v-model="user.name" class="text-field w-input" maxlength="256" type="text" id="wf-user-account-name" required />

        <div class="spacer _16"></div>
        <h3 class="field-label">Налаштування паролю</h3>
        <a href="/reset-password">Скидання паролю</a>

        <div class="spacer _24"></div>
        <h3 class="field-label no-margin">Інші налаштування</h3>
        <label class="w-checkbox checkbox-field">
          <input v-model="acceptMarketing" class="w-checkbox-input check-box" type="checkbox" id="wf-user-account-accept-communications" required />
          <span class="checkbox-label w-form-label">Я даю згоду на отримання маркетингових листів.</span>
        </label>

        <div class="spacer _16"></div>
        <button type="submit" class="w-users-useraccountformsavebutton small-button w-button">Зберегти зміни</button>
        <button type="reset" class="w-users-useraccountformcancelbutton small-button light w-button">Відмінити</button>
      </form>

      <div tabindex="-1" id="w-node-_62b23e3845c1a6d0f6be4e49000000000021-a528a148" class="w-users-userformsuccessstate w-form-success">
        <p>Your account was updated successfully.</p>
      </div>

      <div id="w-node-_62b23e3845c1a6d0f6be4e49000000000024-a528a148" style="display:none" data-wf-user-form-error="true" class="w-users-userformerrorstate w-form-fail">
        <div class="user-form-error-msg" wf-account-update-form-general-error-error="There was an error updating your account. Please try again, or contact us if you continue to have problems.">
          There was an error updating your account. Please try again, or contact us if you continue to have problems.
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      user: {
        email: '', // Initialize with user's email
        name: ''   // Initialize with user's name
      },
      acceptMarketing: true // Initialize checkbox state as needed
    };
  },
  methods: {
    saveChanges() {
      // Simulate saving changes (replace with actual logic)
      console.log('Saving changes...', this.user);

      // Show success message (replace with actual success handling)
      const successNode = document.getElementById('w-node-_62b23e3845c1a6d0f6be4e49000000000021-a528a148');
      if (successNode) {
        successNode.style.display = 'block';
      }

      // Hide error message (replace with actual error handling)
      const errorNode = document.getElementById('w-node-_62b23e3845c1a6d0f6be4e49000000000024-a528a148');
      if (errorNode) {
        errorNode.style.display = 'none';
      }
    }
  }
};
</script>

<style scoped>
/* Scoped styles for UserAccount component */
</style>
