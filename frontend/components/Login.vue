<template>
    <div class="public-page tw:px-4 tw:py-10">
        <div class="tw:w-full tw:max-w-md">
            <div
                class="tw:overflow-hidden tw:rounded-2xl tw:bg-white tw:shadow-xl tw:shadow-black/10 tw:ring-1 tw:ring-black/5 tw:dark:bg-gray-900 tw:dark:shadow-black/40 tw:dark:ring-white/10"
            >
                <div class="tw:bg-gradient-to-br tw:from-brand-500 tw:to-brand-800 tw:px-8 tw:py-10 tw:text-center">
                    <div
                        class="tw:mx-auto tw:mb-4 tw:flex tw:h-14 tw:w-14 tw:items-center tw:justify-center tw:rounded-full tw:bg-white/15 tw:ring-1 tw:ring-white/30"
                    >
                        <icon-ic-vpn-key class="tw:h-7 tw:w-7 tw:text-white"/>
                    </div>

                    <h2
                        v-if="hideProductName"
                        class="tw:text-2xl tw:font-semibold tw:tracking-tight tw:text-white"
                    >
                        {{ $gettext('Welcome!') }}
                    </h2>
                    <h2
                        v-else
                        class="tw:text-2xl tw:font-semibold tw:tracking-tight tw:text-white"
                    >
                        {{ $gettext('Welcome to AzuraCast!') }}
                    </h2>
                    <h3
                        v-if="instanceName"
                        class="tw:mt-1 tw:text-sm tw:text-white/80"
                    >
                        {{ instanceName }}
                    </h3>
                </div>

                <div class="tw:px-8 tw:py-8">
                    <form
                        id="login-form"
                        action=""
                        method="post"
                        class="tw:space-y-5"
                    >
                        <div>
                            <label
                                for="username"
                                class="tw:mb-1.5 tw:flex tw:items-center tw:gap-1.5 tw:text-sm tw:font-medium tw:text-gray-700 tw:dark:text-gray-200"
                            >
                                <icon-ic-email class="tw:h-4 tw:w-4 tw:shrink-0 tw:text-gray-400"/>
                                {{ $gettext('E-mail Address') }}
                            </label>
                            <input
                                id="username"
                                type="email"
                                name="username"
                                autocomplete="username webauthn"
                                :placeholder="$gettext('name@example.com')"
                                :aria-label="$gettext('E-mail Address')"
                                required
                                autofocus
                                class="tw:block tw:w-full tw:rounded-lg tw:border tw:border-gray-300 tw:bg-white tw:px-3.5 tw:py-2.5 tw:text-sm tw:text-gray-900 tw:shadow-sm tw:transition tw:placeholder:text-gray-400 tw:focus:border-brand-500 tw:focus:ring-2 tw:focus:ring-brand-500/30 tw:focus:outline-none tw:dark:border-gray-700 tw:dark:bg-gray-800 tw:dark:text-white tw:dark:placeholder:text-gray-500"
                            >
                        </div>

                        <div>
                            <label
                                for="password"
                                class="tw:mb-1.5 tw:flex tw:items-center tw:gap-1.5 tw:text-sm tw:font-medium tw:text-gray-700 tw:dark:text-gray-200"
                            >
                                <icon-ic-vpn-key class="tw:h-4 tw:w-4 tw:shrink-0 tw:text-gray-400"/>
                                {{ $gettext('Password') }}
                            </label>
                            <input
                                id="password"
                                type="password"
                                name="password"
                                autocomplete="current-password"
                                :placeholder="$gettext('Enter your password')"
                                :aria-label="$gettext('Password')"
                                required
                                class="tw:block tw:w-full tw:rounded-lg tw:border tw:border-gray-300 tw:bg-white tw:px-3.5 tw:py-2.5 tw:text-sm tw:text-gray-900 tw:shadow-sm tw:transition tw:placeholder:text-gray-400 tw:focus:border-brand-500 tw:focus:ring-2 tw:focus:ring-brand-500/30 tw:focus:outline-none tw:dark:border-gray-700 tw:dark:bg-gray-800 tw:dark:text-white tw:dark:placeholder:text-gray-500"
                            >
                        </div>

                        <div class="tw:flex tw:items-center">
                            <input
                                id="frm_remember_me"
                                type="checkbox"
                                name="remember"
                                value="1"
                                class="tw:h-4 tw:w-4 tw:rounded tw:border-gray-300 tw:text-brand-600 tw:focus:ring-2 tw:focus:ring-brand-500/40 tw:dark:border-gray-600 tw:dark:bg-gray-800"
                            >
                            <label
                                for="frm_remember_me"
                                class="tw:ml-2 tw:text-sm tw:text-gray-600 tw:dark:text-gray-300"
                            >
                                {{ $gettext('Remember me') }}
                            </label>
                        </div>

                        <button
                            type="submit"
                            role="button"
                            :title="$gettext('Sign In')"
                            class="tw:flex tw:w-full tw:appearance-none tw:items-center tw:justify-center tw:rounded-lg tw:border-0 tw:bg-brand-600 tw:px-4 tw:py-2.5 tw:text-sm tw:font-semibold tw:text-white tw:shadow-sm tw:transition tw:hover:bg-brand-700 tw:focus:outline-none tw:focus:ring-2 tw:focus:ring-brand-500 tw:focus:ring-offset-2 tw:dark:focus:ring-offset-gray-900"
                        >
                            {{ $gettext('Sign In') }}
                        </button>
                    </form>

                    <form
                        v-if="passkeySupported"
                        id="webauthn-form"
                        ref="$webAuthnForm"
                        :action="webAuthnUrl"
                        method="post"
                        class="tw:mt-5"
                    >
                        <input
                            type="hidden"
                            name="validateData"
                            :value="validateData"
                        >

                        <div class="tw:relative tw:mb-4">
                            <div class="tw:absolute tw:inset-0 tw:flex tw:items-center">
                                <div class="tw:w-full tw:border-t tw:border-gray-200 tw:dark:border-gray-700"/>
                            </div>
                            <div class="tw:relative tw:flex tw:justify-center tw:text-xs">
                                <span class="tw:bg-white tw:px-2 tw:text-gray-400 tw:dark:bg-gray-900">
                                    {{ $gettext('or') }}
                                </span>
                            </div>
                        </div>

                        <button
                            type="button"
                            role="button"
                            :title="$gettext('Sign In with Passkey')"
                            class="tw:flex tw:w-full tw:appearance-none tw:items-center tw:justify-center tw:gap-2 tw:rounded-lg tw:border tw:border-gray-300 tw:bg-white tw:px-4 tw:py-2.5 tw:text-sm tw:font-medium tw:text-gray-700 tw:shadow-sm tw:transition tw:hover:bg-gray-50 tw:focus:outline-none tw:focus:ring-2 tw:focus:ring-brand-500/40 tw:dark:border-gray-700 tw:dark:bg-gray-800 tw:dark:text-gray-200 tw:dark:hover:bg-gray-700"
                            @click="logInWithPasskey"
                        >
                            {{ $gettext('Sign In with Passkey') }}
                        </button>
                    </form>

                    <p class="tw:mt-6 tw:text-center tw:text-sm tw:text-gray-500 tw:dark:text-gray-400">
                        {{ $gettext('Please log in to continue.') }}
                        <a
                            :href="forgotPasswordUrl"
                            class="tw:font-medium tw:text-brand-600 tw:hover:text-brand-700 tw:dark:text-brand-400 tw:dark:hover:text-brand-300"
                        >
                            {{ $gettext('Forgot your password?') }}
                        </a>
                    </p>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
import { nextTick, onMounted, ref, useTemplateRef } from "vue";
import useWebAuthn, {
    ProcessedValidateResponse,
} from "~/functions/useWebAuthn.ts";
import { useAxios } from "~/vendor/axios.ts";
import IconIcEmail from "~icons/ic/baseline-email";
import IconIcVpnKey from "~icons/ic/baseline-vpn-key";

const props = defineProps<{
    hideProductName: boolean;
    instanceName: string;
    forgotPasswordUrl: string;
    webAuthnUrl: string;
}>();

const {
    isSupported: passkeySupported,
    isConditionalSupported: passkeyConditionalSupported,
    doValidate,
} = useWebAuthn();

const { axios } = useAxios();

const $webAuthnForm = useTemplateRef("$webAuthnForm");

const validateArgs = ref<object | null>(null);
const validateData = ref<string | null>(null);

const handleValidationResponse = async (
    validateResp: ProcessedValidateResponse,
) => {
    validateData.value = JSON.stringify(validateResp);
    await nextTick();
    $webAuthnForm.value?.submit();
};

const logInWithPasskey = async () => {
    if (validateArgs.value === null) {
        validateArgs.value = (await axios.get<object>(props.webAuthnUrl)).data;
    }

    try {
        const validateResp = await doValidate(validateArgs.value, false);
        await handleValidationResponse(validateResp);
    } catch (e) {
        console.error(e);
    }
};

onMounted(async () => {
    const isConditionalSupported = await passkeyConditionalSupported();
    if (!isConditionalSupported) {
        return;
    }

    // Call WebAuthn authentication
    validateArgs.value = (await axios.get<object>(props.webAuthnUrl)).data;

    try {
        const validateResp = await doValidate(validateArgs.value, true);
        await handleValidationResponse(validateResp);
    } catch (e) {
        console.error(e);
    }
});
</script>
